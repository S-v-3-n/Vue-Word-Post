<script setup lang="ts">
import { TresCanvas } from '@tresjs/core'
import { Sphere, OrbitControls, Text3D } from '@tresjs/cientos'
import { ref } from 'vue'

const strings = ref(['Hello', 'World', 'TresJS'])
</script>

<template>
    <TresCanvas clear-color="#f0f0f0" window-size>

        <!-- Lights -->
        <TresAmbientLight :intensity="0.6" />
        <TresDirectionalLight :position="[5, 5, 5]" :intensity="1" />

        <!-- 3 Bubble Objects -->
        <TresGroup v-for="(text, index) in strings" :key="index" :position="[index * 3 - 3, 0, 0]">
            <!-- Bubble Sphere -->
            <Sphere :args="[1.3, 32, 32]">
                <TresMeshPhysicalMaterial :color="`hsl(${index * 120}, 70%, 75%)`" :roughness="0.1" :transmission="1"
                    :thickness="0.5" :transparent="true" :opacity="0.9" />
            </Sphere>

            <!-- 3D Text -->
            <Suspense>
                <Text3D
                font="/fonts/helvetiker_regular.typeface.json"
                :size="0.4"
                :height="0.1"
                :position="[-text.length * 0.12, -0.15, 1.3]"
                >
                {{ text }}
                <TresMeshStandardMaterial color="#222" />
                </Text3D>

                <!-- Optional fallback -->
                <template #fallback>
                <TresMesh>
                    <TresBoxGeometry :args="[0.5, 0.2, 0.1]" />
                    <TresMeshBasicMaterial color="gray" />
                </TresMesh>
                </template>
            </Suspense>
        </TresGroup>

        <OrbitControls />
    </TresCanvas>
</template>

<style scoped>
canvas {
    width: 100%;
    height: 100vh;
}
</style>
