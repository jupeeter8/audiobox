<script lang="ts">
    import { onMount } from 'svelte';
    import {Map, setWorkerUrl, Marker} from 'maplibre-gl';
    import 'maplibre-gl/dist/maplibre-gl.css';
    import workerUrl from 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url';
    setWorkerUrl(workerUrl);

    let { marker, inMapAnimation = $bindable() }: { marker: number[], inMapAnimation: boolean }= $props()

    // Pixels reserved at the bottom (Walkman). Larger value pushes the marker higher on screen.
    const BOTTOM_PADDING = 300

    const lngLat = $derived<[number, number]>([marker[0], marker[1]])

    let map: Map
    let mapMarker: Marker
    let mapContainer: HTMLDivElement

    onMount(() =>{
        map = new Map({
            container: mapContainer,
            style: {
                "version": 8,
                "name": "watercolor",
                "sources": {
                    "stadia": {
                        "type": "raster",
                        "tiles": [
                            "https://tiles.stadiamaps.com/tiles/stamen_watercolor/{z}/{x}/{y}.jpg"
                        ],
                        "tileSize": 512
                    },
                    "labels": {
                        "type": "raster",
                        "tiles": ["https://tiles.stadiamaps.com/tiles/stamen_terrain_labels/{z}/{x}/{y}@2x.png"],
                        "tileSize": 512,
                    },
                    "osm": {
                      "type": "raster",
                      "tiles": ["https://tile.openstreetmap.org/{z}/{x}/{y}.png"],
                      "tileSize": 256,
                    }
                },
                "layers": [
                    {"id": "watercolour", "source": "stadia", "type": "raster"},
                    {"id": "osm", "source": "osm", "type": "raster", paint: { "raster-opacity": 0.4 }},
                    { id: "labels", type: "raster", source: "labels" }
                ]
            },
            zoom: 10
        });

        map.setPadding({ bottom: BOTTOM_PADDING })

        map.setCenter(lngLat)
        mapMarker = new Marker().setLngLat(lngLat).addTo(map);
    })

    $effect(() => {
        map.flyTo({center: lngLat, zoom: 10, speed: 2.2})
        map.once('moveend', () => {
            mapMarker.setLngLat(lngLat).addTo(map)
            inMapAnimation = false
        });
    })

</script>
<div bind:this={mapContainer} id=map class="h-[100vh] w-[100vw]"></div>
