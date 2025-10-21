<template>
  <div class="game-container">
    <div class="game-info">
      <h1>Shooting Game</h1>
      <p>Score: {{ score }}</p>
      <p>Enemies Destroyed: {{ enemiesDestroyed }}</p>
      <p class="controls">Move mouse to control plane | Left click to shoot | ESC to pause</p>
    </div>
    <div ref="gameCanvas" class="game-canvas"></div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

export default {
  name: 'App',
  setup() {
    const gameCanvas = ref(null)
    const score = ref(0)
    const enemiesDestroyed = ref(0)

    // Game state
    let scene, camera, renderer
    let plane, bullets = [], enemies = []
    let mouseX = 0, mouseY = 0
    let isShooting = false
    let lastBulletTime = 0
    let lastUpdateTime = 0
    let animationId = null
    let textureLoader

    // Game constants
    const BULLET_SPEED = 0.08
    const ENEMY_SPEED = 0.02
    const BULLET_COOLDOWN = 100 // ms
    const UPDATE_INTERVAL = 16 // ~60fps
    const MAX_ENEMIES = 5
    const ENEMY_SPAWN_CHANCE = 0.6
    const COLLISION_TOLERANCE_Y = 0.40
    const COLLISION_TOLERANCE_X = 0.30
    const WORLD_BOUNDARY = 5

    // Initialize Three.js scene
    const initScene = () => {
      // Scene setup
      scene = new THREE.Scene()
      scene.background = new THREE.Color(0x000033)

      // Camera setup (orthographic for 2D game)
      const aspect = window.innerWidth / window.innerHeight
      camera = new THREE.OrthographicCamera(
        -WORLD_BOUNDARY * aspect,
        WORLD_BOUNDARY * aspect,
        WORLD_BOUNDARY,
        -WORLD_BOUNDARY,
        0.1,
        1000
      )
      camera.position.z = 10

      // Renderer setup
      renderer = new THREE.WebGLRenderer({ antialias: true })
      renderer.setSize(window.innerWidth, window.innerHeight)
      gameCanvas.value.appendChild(renderer.domElement)

      // Texture loader
      textureLoader = new THREE.TextureLoader()

      // Lighting
      const ambientLight = new THREE.AmbientLight(0xffffff, 0.8)
      scene.add(ambientLight)

      const directionalLight = new THREE.DirectionalLight(0xffffff, 0.5)
      directionalLight.position.set(0, 0, 10)
      scene.add(directionalLight)

      // Create player plane
      createPlane()

      // Handle window resize
      window.addEventListener('resize', onWindowResize)
    }

    // Create player plane
    const createPlane = () => {
      const geometry = new THREE.PlaneGeometry(1, 1)

      // Try to load texture, fallback to colored plane
      textureLoader.load(
        '/plane.bmp',
        (texture) => {
          const material = new THREE.MeshBasicMaterial({
            map: texture,
            transparent: true,
            side: THREE.DoubleSide
          })
          plane = new THREE.Mesh(geometry, material)
          plane.scale.set(0.8, 0.8, 1)
          plane.position.set(0, -4, 0)
          scene.add(plane)
        },
        undefined,
        (error) => {
          // Fallback to colored plane if texture fails to load
          console.warn('Plane texture not found, using colored plane')
          const material = new THREE.MeshBasicMaterial({
            color: 0x00ff00,
            side: THREE.DoubleSide
          })
          plane = new THREE.Mesh(geometry, material)
          plane.scale.set(0.8, 0.8, 1)
          plane.position.set(0, -4, 0)
          scene.add(plane)
        }
      )
    }

    // Create a bullet
    const createBullet = (x, y) => {
      const geometry = new THREE.PlaneGeometry(0.2, 0.4)

      textureLoader.load(
        '/bullet.bmp',
        (texture) => {
          const material = new THREE.MeshBasicMaterial({
            map: texture,
            transparent: true,
            side: THREE.DoubleSide
          })
          const bullet = new THREE.Mesh(geometry, material)
          bullet.position.set(x, y, 0)
          scene.add(bullet)
          bullets.push({ mesh: bullet, x, y })
        },
        undefined,
        (error) => {
          // Fallback to colored bullet
          const material = new THREE.MeshBasicMaterial({
            color: 0xffff00,
            side: THREE.DoubleSide
          })
          const bullet = new THREE.Mesh(geometry, material)
          bullet.position.set(x, y, 0)
          scene.add(bullet)
          bullets.push({ mesh: bullet, x, y })
        }
      )
    }

    // Create an enemy
    const createEnemy = () => {
      const geometry = new THREE.PlaneGeometry(0.8, 0.8)
      const x = (Math.random() - 0.5) * 8 // Random x position
      const y = WORLD_BOUNDARY

      textureLoader.load(
        '/enemy.bmp',
        (texture) => {
          const material = new THREE.MeshBasicMaterial({
            map: texture,
            transparent: true,
            side: THREE.DoubleSide
          })
          const enemy = new THREE.Mesh(geometry, material)
          enemy.position.set(x, y, 0)
          scene.add(enemy)
          enemies.push({ mesh: enemy, x, y })
        },
        undefined,
        (error) => {
          // Fallback to colored enemy
          const material = new THREE.MeshBasicMaterial({
            color: 0xff0000,
            side: THREE.DoubleSide
          })
          const enemy = new THREE.Mesh(geometry, material)
          enemy.position.set(x, y, 0)
          scene.add(enemy)
          enemies.push({ mesh: enemy, x, y })
        }
      )
    }

    // Update bullets
    const updateBullets = () => {
      // Move bullets upward
      for (let i = bullets.length - 1; i >= 0; i--) {
        bullets[i].y += BULLET_SPEED
        bullets[i].mesh.position.y = bullets[i].y

        // Remove bullets that are off-screen
        if (bullets[i].y > WORLD_BOUNDARY) {
          scene.remove(bullets[i].mesh)
          bullets[i].mesh.geometry.dispose()
          bullets[i].mesh.material.dispose()
          bullets.splice(i, 1)
        }
      }

      // Spawn new bullet if shooting
      const currentTime = Date.now()
      if (isShooting && currentTime - lastBulletTime > BULLET_COOLDOWN) {
        if (plane) {
          createBullet(plane.position.x, plane.position.y)
          lastBulletTime = currentTime
        }
      }
    }

    // Update enemies
    const updateEnemies = () => {
      // Spawn new enemies
      if (enemies.length < MAX_ENEMIES && Math.random() < ENEMY_SPAWN_CHANCE) {
        createEnemy()
      }

      // Move enemies downward
      for (let i = enemies.length - 1; i >= 0; i--) {
        enemies[i].y -= ENEMY_SPEED
        enemies[i].mesh.position.y = enemies[i].y

        // Remove enemies that are off-screen
        if (enemies[i].y < -WORLD_BOUNDARY) {
          scene.remove(enemies[i].mesh)
          enemies[i].mesh.geometry.dispose()
          enemies[i].mesh.material.dispose()
          enemies.splice(i, 1)
        }
      }
    }

    // Collision detection
    const processCollision = () => {
      for (let i = bullets.length - 1; i >= 0; i--) {
        for (let j = enemies.length - 1; j >= 0; j--) {
          const bullet = bullets[i]
          const enemy = enemies[j]

          // Check if bullet and enemy collide
          const dx = Math.abs(bullet.x - enemy.x)
          const dy = Math.abs(bullet.y - enemy.y)

          if (dx < COLLISION_TOLERANCE_X && dy < COLLISION_TOLERANCE_Y) {
            // Remove bullet
            scene.remove(bullet.mesh)
            bullet.mesh.geometry.dispose()
            bullet.mesh.material.dispose()
            bullets.splice(i, 1)

            // Remove enemy
            scene.remove(enemy.mesh)
            enemy.mesh.geometry.dispose()
            enemy.mesh.material.dispose()
            enemies.splice(j, 1)

            // Update score
            score.value += 10
            enemiesDestroyed.value += 1

            break // Bullet destroyed, no need to check more enemies
          }
        }
      }
    }

    // Mouse move handler
    const onMouseMove = (event) => {
      if (!plane) return

      // Convert mouse position to world coordinates
      const aspect = window.innerWidth / window.innerHeight
      mouseX = ((event.clientX / window.innerWidth) * 2 - 1) * WORLD_BOUNDARY * aspect
      mouseY = -((event.clientY / window.innerHeight) * 2 - 1) * WORLD_BOUNDARY

      // Update plane position
      plane.position.x = mouseX
      // Keep plane near bottom but allow some vertical movement
      plane.position.y = Math.max(mouseY, -4.5)
    }

    // Mouse down handler
    const onMouseDown = (event) => {
      if (event.button === 0) { // Left click
        isShooting = true
      }
    }

    // Mouse up handler
    const onMouseUp = (event) => {
      if (event.button === 0) { // Left click
        isShooting = false
      }
    }

    // Keyboard handler
    const onKeyDown = (event) => {
      if (event.key === 'Escape') {
        // Toggle pause (for now, just stop shooting)
        isShooting = false
      }
    }

    // Window resize handler
    const onWindowResize = () => {
      const aspect = window.innerWidth / window.innerHeight
      camera.left = -WORLD_BOUNDARY * aspect
      camera.right = WORLD_BOUNDARY * aspect
      camera.top = WORLD_BOUNDARY
      camera.bottom = -WORLD_BOUNDARY
      camera.updateProjectionMatrix()
      renderer.setSize(window.innerWidth, window.innerHeight)
    }

    // Game loop
    const gameLoop = () => {
      const currentTime = Date.now()

      // Update game state at fixed intervals
      if (currentTime - lastUpdateTime > UPDATE_INTERVAL) {
        updateBullets()
        updateEnemies()
        processCollision()
        lastUpdateTime = currentTime
      }

      // Render scene
      renderer.render(scene, camera)

      animationId = requestAnimationFrame(gameLoop)
    }

    // Setup and cleanup
    onMounted(() => {
      initScene()
      gameLoop()

      // Add event listeners
      window.addEventListener('mousemove', onMouseMove)
      window.addEventListener('mousedown', onMouseDown)
      window.addEventListener('mouseup', onMouseUp)
      window.addEventListener('keydown', onKeyDown)
    })

    onUnmounted(() => {
      // Cancel animation frame
      if (animationId) {
        cancelAnimationFrame(animationId)
      }

      // Remove event listeners
      window.removeEventListener('mousemove', onMouseMove)
      window.removeEventListener('mousedown', onMouseDown)
      window.removeEventListener('mouseup', onMouseUp)
      window.removeEventListener('keydown', onKeyDown)
      window.removeEventListener('resize', onWindowResize)

      // Cleanup Three.js resources
      if (renderer) {
        renderer.dispose()
      }

      // Cleanup geometries and materials
      bullets.forEach(bullet => {
        bullet.mesh.geometry.dispose()
        bullet.mesh.material.dispose()
      })
      enemies.forEach(enemy => {
        enemy.mesh.geometry.dispose()
        enemy.mesh.material.dispose()
      })
    })

    return {
      gameCanvas,
      score,
      enemiesDestroyed
    }
  }
}
</script>

<style scoped>
.game-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.game-info {
  position: absolute;
  top: 20px;
  left: 20px;
  color: white;
  background: rgba(0, 0, 0, 0.5);
  padding: 15px;
  border-radius: 8px;
  z-index: 10;
  font-family: Arial, sans-serif;
}

.game-info h1 {
  margin: 0 0 10px 0;
  font-size: 24px;
}

.game-info p {
  margin: 5px 0;
  font-size: 16px;
}

.game-info .controls {
  margin-top: 10px;
  font-size: 12px;
  opacity: 0.8;
}

.game-canvas {
  width: 100%;
  height: 100%;
}
</style>
