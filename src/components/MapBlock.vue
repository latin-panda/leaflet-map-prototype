<script setup lang="ts">
import { onMounted, ref } from 'vue';
import * as L from 'leaflet';
import 'leaflet-editable';
import 'leaflet.path.drag';
import type { FeatureCollection, Feature } from 'geojson';

interface Change {
  layer: L.Layer;
  type: 'position' | 'vertex';
  previous: any;
  index?: number;
}

const mapContainer = ref<HTMLElement | null>(null);
const mapRef = ref<L.Map | null>(null);
const geoJsonLayerRef = ref<L.GeoJSON<any, any> | null>(null);
const activeLayer = ref<'points' | 'polygons'>('points');
const isEditMode = ref(false);
const currentSelected = ref<L.Layer | null>(null);
const clickedOnLayer = ref(false);
const changeStack = ref<Change[]>([]);
const tempChange = ref<Change | null>(null);

const originalPointColor = '#ff7800';
const originalPolygonColor = '#3388ff';
const selectedColor = '#ff0000';

const deepCloneLatLngs = (input: any): any => {
  if (Array.isArray(input)) {
    return input.map(deepCloneLatLngs);
  }

  if (input instanceof L.LatLng) {
    return new L.LatLng(input.lat, input.lng, input.alt);
  }

  return input;
};

const createPointsLayer = (data: FeatureCollection): L.GeoJSON<any, any> => {
  return L.geoJSON(data, {
    pointToLayer: (_feature: Feature, latlng: L.LatLng) => {
      const circleMarker = L.circleMarker(latlng, {
        radius: 5,
        fillColor: originalPointColor,
        color: '#000',
        weight: 1,
        opacity: 1,
        fillOpacity: 0.8,
      });
      (circleMarker as any).originalColor = originalPointColor;
      circleMarker.on('click', onFeatureClick);
      return circleMarker;
    },
  });
};

const createPolygonsLayer = (data: FeatureCollection): L.GeoJSON<any, any> => {
  return L.geoJSON(data, {
    style: {
      fillColor: originalPolygonColor,
      color: '#000',
      weight: 1,
      opacity: 1,
      fillOpacity: 0.6,
    },
    onEachFeature: (_feature, layer) => {
      (layer as any).originalColor = originalPolygonColor;
      layer.on('click', onFeatureClick);
    },
  });
};

const loadGeoJson = async (type: 'points' | 'polygons') => {
  // ToDo: Make the file source an input parameter of this component.
  const fileName = type === 'points' ? '/10000-points.geojson' : '/1000-polygons-of-200-points.geojson';

  try {
    const response = await fetch(fileName);
    if (!response.ok) {
      throw new Error(`Failed to fetch ${type} GeoJSON`);
    }

    const data = await response.json() as FeatureCollection;
    if (!mapRef.value) {
      return;
    }

    if (geoJsonLayerRef.value) {
      mapRef.value.removeLayer(geoJsonLayerRef.value as unknown as L.Layer);
      geoJsonLayerRef.value = null;
    }

    deselectCurrent();
    geoJsonLayerRef.value = type === 'points' ? createPointsLayer(data) : createPolygonsLayer(data);
    geoJsonLayerRef.value.addTo(mapRef.value as L.Map);

  } catch (error) {
    console.error(`Error loading ${type} GeoJSON:`, error);
  }
};

const onFeatureClick = (e: L.LeafletMouseEvent) => {
  const layer = e.target as L.Layer;
  if (!isEditMode.value) {
    return;
  }

  clickedOnLayer.value = true;
  if (currentSelected.value === layer) {
    return;
  }

  deselectCurrent();
  selectFeature(layer);
};

const selectFeature = (layer: L.Layer) => {
  currentSelected.value = layer;
  // ToDo: figure out the correct typing and remove casting
  (layer as L.Path).setStyle({ fillColor: selectedColor });
  (layer as any).enableEdit();

  if (mapRef.value) {
    mapRef.value.dragging.disable();
  }
};

const deselectCurrent = () => {
  if (!currentSelected.value) {
    return;
  }

  const layer = currentSelected.value;
  // ToDo: figure out the correct typing and remove casting
  (layer as L.Path).setStyle({ fillColor: (layer as any).originalColor });
  (layer as any).disableEdit();

  if (mapRef.value) {
    mapRef.value.dragging.enable();
  }

  currentSelected.value = null;
};

const toggleEditMode = () => {
  isEditMode.value = !isEditMode.value;
  if (!isEditMode.value) {
    deselectCurrent();
  }
};

const rollbackLast = () => {
  if (!changeStack.value.length) {
    return;
  }

  const change = changeStack.value.pop()!;
  const layer = change.layer;
  const isPositionChange = change.type === 'position';
  const isVertexChange = change.type === 'vertex';
  const isPoint = layer instanceof L.CircleMarker;
  const isPolygon = layer instanceof L.Polygon;

  if (isPositionChange && isPoint) {
    layer.setLatLng(change.previous);

  } else if (isPositionChange && isPolygon) {
    layer.setLatLngs(change.previous);

  } else if (isVertexChange) {
    const latlngs = (layer as L.Polygon).getLatLngs() as L.LatLng[][];
    latlngs[0][change.index!] = change.previous;
    (layer as L.Polygon).setLatLngs(latlngs);
  }

  (layer as L.Path).redraw();
};

onMounted(() => {
  if (!mapContainer.value) {
    console.error('Map container not found');
    return;
  }

  const editOptions = {
    circleMarkerEditorOptions: { draggable: true },
    polygonEditorOptions: { draggable: true }
  } as any;

  // Initialize map with editable: true to auto-create Editable instance
  mapRef.value = L.map(mapContainer.value, {
    editable: true,
    editOptions: editOptions
  }).setView([37.7749, -122.4194], 10);

  const tile = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
    maxZoom: 18,
  });
  tile.addTo(mapRef.value as L.Map);

  mapRef.value.on('click', () => {
    if (!isEditMode.value) {
      return;
    }

    if (clickedOnLayer.value) {
      clickedOnLayer.value = false;
      return;
    }

    deselectCurrent();
  });

  // Whole layer drag
  mapRef.value.on('editable:dragstart', (e) => {
    const previous = e.layer instanceof L.CircleMarker
        ? deepCloneLatLngs(e.layer.getLatLng())
        : deepCloneLatLngs(e.layer.getLatLngs());
    tempChange.value = {
      layer: e.layer,
      type: 'position',
      previous,
    };
  });

  mapRef.value.on('editable:dragend', () => {
    if (tempChange.value) {
      changeStack.value.push(tempChange.value);
      tempChange.value = null;
    }
  });

  // Vertex drag
  mapRef.value.on('editable:vertex:dragstart', (e) => {
    tempChange.value = {
      layer: e.layer,
      type: 'vertex',
      previous: deepCloneLatLngs(e.vertex.getLatLng()),
      index: e.vertex.getIndex(),
    };
  });

  mapRef.value.on('editable:vertex:dragend', () => {
    if (tempChange.value) {
      changeStack.value.push(tempChange.value);
      tempChange.value = null;
    }
  });

  loadGeoJson('points');
});

const switchLayer = (type: 'points' | 'polygons') => {
  if (type !== activeLayer.value) {
    activeLayer.value = type;
    loadGeoJson(type);
  }
};
</script>

<template>
  <div class="map-block-component">
    <div class="tool-bar">
      <button :class="{ 'active-btn': activeLayer === 'points' }" @click="switchLayer('points')">
        Points
      </button>
      <button :class="{ 'active-btn': activeLayer === 'polygons' }" @click="switchLayer('polygons')">
        Polygons
      </button>
      <button :class="{ 'active-btn': isEditMode }" @click="toggleEditMode">
        {{ isEditMode ? 'Disable Edit' : 'Enable Edit' }}
      </button>
      <button @click="rollbackLast" title="Rollback Last Change">
        Rollback
      </button>
    </div>
    <div ref="mapContainer" class="map-container" />
  </div>
</template>

<style>
@import 'leaflet/dist/leaflet.css';

.map-block-component {
  position: relative;
}

.map-container {
  width: 100%;
  height: 400px;
  border-radius: 6px 6px 0 0;
  overflow: hidden;
}

.tool-bar {
  position: absolute;
  z-index: 1000;
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;
  justify-content: flex-start;
  align-items: center;
  background: #fff;
  border-radius: 6px;
  padding: 10px;
  gap: 10px;
  box-shadow: rgba(0, 0, 0, 0.3) 0px 0px 10px;
  bottom: 10px;
  left: 10px;
}

.tool-bar button {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 38px;
  width: auto;
  padding: 0 15px;
  font-size: 16px;
  font-weight: 400;
  cursor: pointer;
  border: none;
  background: #fff;
  outline: none;
}

.tool-bar button.active-btn {
  background: rgba(233, 248, 255, 1);
}

.tool-bar button:hover {
  background: #f1f3f6;
}

.tool-bar button:disabled {
  cursor: not-allowed;
}
</style>
