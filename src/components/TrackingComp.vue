<template>
  <div class="gesture-container">
    <div class="video-wrapper">
      <video ref="video" autoplay playsinline class="input-video"></video>
      <canvas ref="canvas" class="output-canvas"></canvas>
    </div>

    <div class="controls">
      <h3>
        Detected Gesture: <span class="highlight">{{ currentGesture }}</span>
      </h3>
      <p>Finger points: {{ landmarkCount }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { GestureRecognizer, FilesetResolver, DrawingUtils } from '@mediapipe/tasks-vision'

const video = ref(null)
const canvas = ref(null)
const currentGesture = ref('None')
const landmarkCount = ref(0)
let gestureRecognizer = null
let runningMode = 'VIDEO'

const initMediaPipe = async () => {
  const vision = await FilesetResolver.forVisionTasks(
    'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.0/wasm',
  )

  gestureRecognizer = await GestureRecognizer.createFromOptions(vision, {
    baseOptions: {
      modelAssetPath:
        'https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task',
      delegate: 'GPU',
    },
    runningMode: runningMode,
    numHands: 2,
  })

  startWebcam()
}

const startWebcam = async () => {
  const constraints = { video: { width: 1280, height: 720 } }
  const stream = await navigator.mediaDevices.getUserMedia(constraints)
  video.value.srcObject = stream
  video.value.addEventListener('loadeddata', predictWebcam)
}

const predictWebcam = async () => {
  const ctx = canvas.value.getContext('2d')
  canvas.value.width = video.value.videoWidth
  canvas.value.height = video.value.videoHeight

  const drawingUtils = new DrawingUtils(ctx)
  const nowInMs = Date.now()

  const results = gestureRecognizer.recognizeForVideo(video.value, nowInMs)

  ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)

  if (results.landmarks) {
    landmarkCount.value = results.landmarks.length > 0 ? 21 : 0

    for (const landmarks of results.landmarks) {
      // Draw the skeleton connections
      drawingUtils.drawConnectors(landmarks, GestureRecognizer.HAND_CONNECTIONS, {
        color: '#00FF00',
        lineWidth: 5,
      })
      // Draw the individual finger joints (points)
      drawingUtils.drawLandmarks(landmarks, {
        color: '#FF0000',
        lineWidth: 2,
      })
    }
  }

  if (results.gestures.length > 0) {
    currentGesture.value = results.gestures[0][0].categoryName
  } else {
    currentGesture.value = 'None'
  }

  if (results) {
    console.log(results)
    sendDataToTD(results)
  }

  window.requestAnimationFrame(predictWebcam)
}

onMounted(() => {
  initMediaPipe()
})

// Inside your <script setup>
const socket = new WebSocket('ws://localhost:8080')

const sendDataToTD = (results) => {
  if (socket.readyState === WebSocket.OPEN) {
    const payload = {
      gesture: currentGesture.value,
      // Sending only the first hand's landmarks for performance
      // Each landmark is {x, y, z}
      landmarks: results.landmarks[0] || [],
      timestamp: Date.now(),
    }
    socket.send(JSON.stringify(payload))
  }
}
</script>

<style scoped>
.gesture-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: sans-serif;
}
.video-wrapper {
  position: relative;
  width: 640px;
  height: 480px;
}
.input-video {
  position: absolute;
  width: 100%;
  transform: rotateY(180deg); /* Mirror view */
}
.output-canvas {
  position: absolute;
  width: 100%;
  z-index: 10;
  transform: rotateY(180deg); /* Mirror view */
}
.highlight {
  color: #42b983;
  text-transform: uppercase;
}
</style>
