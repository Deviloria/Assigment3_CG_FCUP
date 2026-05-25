# Assignment 3 — Guía completa de Computación Gráfica
**DCC/FCUP — Prof. Verónica Orvalho**

---

## Índice

1. [Visión general y rúbrica](#1-visión-general-y-rúbrica)
2. [Carga de modelos 3D](#2-carga-de-modelos-3d-requisitos-1-2)
3. [Iluminación — Gouraud y Phong](#3-iluminación--gouraud-y-phong-requisitos-3-4-5)
4. [Transformaciones geométricas y jerarquías](#4-transformaciones-geométricas-y-jerarquías-requisito-6)
5. [Curvas de Bézier](#5-curvas-de-bézier-requisitos-7-8-9)
6. [Sistema de partículas](#6-sistema-de-partículas-requisito-10)
7. [Detección de colisiones](#7-detección-de-colisiones-requisito-11)
8. [Plan de implementación](#8-plan-de-implementación)

---

## 1. Visión general y rúbrica

El assignment cubre cinco grandes bloques de conocimiento de gráficos 3D. La rúbrica es acumulativa:

| Nota | Qué debes tener implementado |
|------|------------------------------|
| **0** | Nada implementado, no compila |
| **1** | Algoritmos escritos pero que no compilan |
| **2** | Carga de modelos + Gouraud/Phong + 3 tipos de luz |
| **3** | Todo lo anterior + curva de Bézier básica + curvas encadenadas o con N puntos |
| **4** | Todo lo anterior + objeto en curva + partículas + colisiones |

> **Estrategia:** los puntos 3, 4 y 5 (iluminación) son el mínimo para nota 2. Los puntos 7, 8, 9 (Bézier) son el salto a nota 3. Los puntos 10 y 11 (partículas + colisiones) son el diferenciador para nota 4.

---

## 2. Carga de modelos 3D (requisitos 1, 2)

### ¿Qué hay que saber?

Un modelo 3D está compuesto de tres tipos de datos:

- **Geometría (vértices):** puntos en el espacio 3D que definen la forma del objeto. Cada triángulo tiene tres vértices.
- **Normales:** vectores perpendiculares a la superficie en cada vértice. Son imprescindibles para calcular la iluminación correctamente — sin normales, no puedes calcular Phong ni Gouraud.
- **Coordenadas UV (textura):** valores (u, v) entre 0 y 1 que indican qué parte de la imagen de textura corresponde a cada vértice.

### Formato OBJ

El formato `.obj` es el más común para este tipo de assignment. Su estructura es:

```
v  0.5  1.0  0.0      # vértice (x, y, z)
vn 0.0  1.0  0.0      # normal (x, y, z)
vt 0.5  0.5           # coordenada UV (u, v)
f  1/1/1  2/2/2  3/3/3  # cara: índice_vértice/índice_uv/índice_normal
```

### En Unity

Unity carga `.obj` y `.fbx` automáticamente si los colocas en la carpeta `Assets/`. Para acceder a los datos por código:

```csharp
// Obtener la malla de un objeto
MeshFilter mf = GetComponent<MeshFilter>();
Mesh mesh = mf.mesh;

Vector3[] vertices = mesh.vertices;   // posiciones
Vector3[] normals  = mesh.normals;    // normales (necesarias para iluminación)
Vector2[] uvs      = mesh.uv;         // coordenadas de textura
int[]     triangles = mesh.triangles; // índices de triángulos
```

### Aplicar textura en Unity

```csharp
// Cargar textura desde Resources/
Texture2D tex = Resources.Load<Texture2D>("nombre_textura");
GetComponent<Renderer>().material.mainTexture = tex;
```

> **Importante:** para que las normales funcionen bien con iluminación, el modelo debe tenerlas definidas. Si no las tiene, Unity puede calcularlas automáticamente con `mesh.RecalculateNormals()`, aunque con menor calidad que las normales originales del artista.

---

## 3. Iluminación — Gouraud y Phong (requisitos 3, 4, 5)

### 3.1 El modelo de iluminación de Phong

Toda la iluminación clásica en gráficos 3D se basa en el **modelo de reflexión de Phong**. La luz final que percibes en un punto de la superficie es la suma de tres componentes:

```
I_total = I_ambient + I_diffuse + I_specular
```

Cada componente representa un fenómeno físico distinto:

#### Componente ambiental (ambient)

Simula la luz indirecta que rebota por toda la escena. Es un color base uniforme, no depende de la geometría:

```
I_ambient = Ka × La
```

- `Ka` = coeficiente ambiental del material (color base del objeto)
- `La` = color/intensidad de la luz ambiental de la escena

#### Componente difusa (diffuse)

Simula la luz que choca con la superficie y se dispersa igualmente en todas las direcciones (superficies mate). Sí depende de la geometría — concretamente del ángulo entre la normal y la dirección hacia la luz:

```
I_diffuse = Kd × Ld × max(0, dot(N, L))
```

- `Kd` = coeficiente difuso del material
- `Ld` = color/intensidad de la luz
- `N` = normal del punto (vector unitario perpendicular a la superficie)
- `L` = vector unitario desde el punto hasta la fuente de luz
- `dot(N, L)` = coseno del ángulo entre N y L. Si la luz viene de frente (N y L paralelos), es 1 (máxima luz). Si viene de lado, es menor. El `max(0, ...)` evita valores negativos cuando la luz está detrás.

#### Componente especular (specular)

Simula los brillos de superficies pulidas — la reflexión concentrada de la luz:

```
I_specular = Ks × Ls × max(0, dot(R, V))^shininess
```

- `Ks` = coeficiente especular del material
- `Ls` = color de la luz
- `R` = vector de reflexión de la luz: `R = 2 × dot(N, L) × N - L`
- `V` = vector desde el punto hacia la cámara
- `shininess` = exponente de brillo (mayor valor = brillo más concentrado y pequeño)

### 3.2 Gouraud vs Phong shading — la diferencia clave

Ambos usan exactamente la misma fórmula de iluminación. La diferencia está en **dónde** se ejecuta el cálculo dentro de la pipeline de renderizado:

#### Gouraud shading

El cálculo de iluminación ocurre en el **vertex shader** — una vez por vértice. Luego el color resultante se interpola linealmente entre los vértices para colorear todos los píxeles del triángulo.

- **Ventaja:** rápido, menos cálculos.
- **Desventaja:** los brillos especulares pueden desaparecer o verse mal si el punto de máximo brillo está en el interior de un triángulo y no cerca de un vértice.

```hlsl
// VERTEX SHADER — Gouraud
struct v2f {
    float4 pos   : SV_POSITION;
    float4 color : COLOR;          // color calculado aquí
};

v2f vert(appdata_base v) {
    v2f o;
    o.pos = UnityObjectToClipPos(v.vertex);

    float3 worldNormal = UnityObjectToWorldNormal(v.normal);
    float3 worldPos    = mul(unity_ObjectToWorld, v.vertex).xyz;
    float3 L = normalize(_WorldSpaceLightPos0.xyz - worldPos);
    float3 V = normalize(_WorldSpaceCameraPos - worldPos);
    float3 R = reflect(-L, worldNormal);

    float  diff = max(0, dot(worldNormal, L));
    float  spec = pow(max(0, dot(R, V)), _Shininess);

    o.color = _AmbientColor
            + _LightColor0 * _DiffuseColor  * diff
            + _LightColor0 * _SpecularColor * spec;
    return o;
}

// FRAGMENT SHADER — solo pasa el color interpolado
float4 frag(v2f i) : SV_Target {
    return i.color;
}
```

#### Phong shading

El cálculo de iluminación ocurre en el **fragment shader** — una vez por píxel. Lo que se interpola entre vértices no es el color, sino las normales, que luego se usan para calcular la luz en cada píxel.

- **Ventaja:** brillos correctos, calidad visual mucho mejor.
- **Desventaja:** más costoso computacionalmente.

```hlsl
// VERTEX SHADER — Phong
struct v2f {
    float4 pos         : SV_POSITION;
    float3 worldNormal : TEXCOORD0;   // normal en espacio mundo
    float3 worldPos    : TEXCOORD1;   // posición en espacio mundo
};

v2f vert(appdata_base v) {
    v2f o;
    o.pos         = UnityObjectToClipPos(v.vertex);
    o.worldNormal = UnityObjectToWorldNormal(v.normal);
    o.worldPos    = mul(unity_ObjectToWorld, v.vertex).xyz;
    return o;
}

// FRAGMENT SHADER — iluminación calculada aquí por píxel
float4 frag(v2f i) : SV_Target {
    float3 N = normalize(i.worldNormal);
    float3 L = normalize(_WorldSpaceLightPos0.xyz - i.worldPos);
    float3 V = normalize(_WorldSpaceCameraPos - i.worldPos);
    float3 R = reflect(-L, N);

    float  diff = max(0, dot(N, L));
    float  spec = pow(max(0, dot(R, V)), _Shininess);

    float4 color = _AmbientColor
                 + _LightColor0 * _DiffuseColor  * diff
                 + _LightColor0 * _SpecularColor * spec;
    return color;
}
```

### 3.3 Los tres tipos de luz (requisito 4)

#### Luz ambiental (ambient light)

No tiene posición ni dirección. Ilumina todo igualmente. Simula la luz reflejada por el entorno:

```csharp
// En Unity: RenderSettings.ambientLight
RenderSettings.ambientLight = new Color(0.1f, 0.1f, 0.15f);

// En shader: constante global
float4 _AmbientColor = float4(0.1, 0.1, 0.15, 1);
```

#### Luz direccional (directional light)

Tiene dirección pero no posición (como el sol — viene de muy lejos). Todos los puntos de la escena reciben la luz con el mismo ángulo:

```
L = normalize(-lightDirection)  // igual para todos los puntos
```

```csharp
// En Unity: GameObject con componente Light, Type = Directional
Light dirLight = gameObject.AddComponent<Light>();
dirLight.type  = LightType.Directional;
dirLight.color = Color.white;
dirLight.transform.rotation = Quaternion.Euler(45f, 45f, 0f);
```

#### Luz puntual o spot (spot light)

Tiene posición y un ángulo de apertura (cono). La intensidad decrece con la distancia y con el ángulo respecto al centro del cono:

```
L       = normalize(lightPos - surfacePos)   // diferente para cada punto
attenuation = 1 / (distancia^2)              // atenuación con distancia
spotFactor  = dot(L, spotDir) > cos(cutoff)  // dentro/fuera del cono
```

```csharp
// En Unity: componente Light, Type = Spot
Light spotLight = gameObject.AddComponent<Light>();
spotLight.type       = LightType.Spot;
spotLight.spotAngle  = 45f;
spotLight.range      = 20f;
spotLight.color      = Color.yellow;
```

### 3.4 Control de luces por teclado (requisito 5)

```csharp
// LightController.cs
public class LightController : MonoBehaviour {
    public Light targetLight;
    public Transform target;      // objeto alrededor del cual orbitar
    public float orbitSpeed = 60f;
    public float moveSpeed  = 5f;

    void Update() {
        // Rotación automática alrededor de un objeto
        if (Input.GetKey(KeyCode.R)) {
            transform.RotateAround(target.position, Vector3.up,
                                   orbitSpeed * Time.deltaTime);
        }

        // Movimiento libre con flechas/WASD
        float h = Input.GetAxis("Horizontal");
        float v = Input.GetAxis("Vertical");
        transform.Translate(new Vector3(h, 0, v) * moveSpeed * Time.deltaTime);

        // Subir/bajar
        if (Input.GetKey(KeyCode.Q)) transform.Translate(Vector3.up   * moveSpeed * Time.deltaTime);
        if (Input.GetKey(KeyCode.E)) transform.Translate(Vector3.down  * moveSpeed * Time.deltaTime);

        // Cambiar intensidad
        if (Input.GetKey(KeyCode.Plus))  targetLight.intensity += Time.deltaTime;
        if (Input.GetKey(KeyCode.Minus)) targetLight.intensity -= Time.deltaTime;
    }
}
```

---

## 4. Transformaciones geométricas y jerarquías (requisito 6)

### ¿Qué es una jerarquía en 3D?

Una jerarquía es una cadena de objetos donde cada hijo hereda las transformaciones de su padre. El ejemplo clásico es un **brazo robótico**:

```
Hombro (root)
  └── Codo (hijo del hombro)
       └── Muñeca (hijo del codo)
              └── Dedo (hijo de la muñeca)
```

Cuando el hombro rota, todos los hijos se mueven con él. Pero el codo puede rotar de forma independiente sin mover el hombro. Esto se implementa con la multiplicación de matrices de transformación:

```
M_muñeca = M_hombro × M_codo × M_muñeca_local
```

### Implementación en Unity

En Unity las jerarquías se crean anidando GameObjects en el panel Hierarchy. Por código:

```csharp
// HierarchyArm.cs — brazo robótico con 3 niveles
public class HierarchyArm : MonoBehaviour {

    Transform shoulder, elbow, wrist;
    public float rotSpeed = 60f;

    void Start() {
        // Crear jerarquía por código
        GameObject shoulderGO = CreateSegment("Shoulder", null,
                                               Vector3.zero, new Vector3(0.3f,1f,0.3f));
        GameObject elbowGO    = CreateSegment("Elbow", shoulderGO.transform,
                                               new Vector3(0, 1.2f, 0), new Vector3(0.25f,0.9f,0.25f));
        GameObject wristGO    = CreateSegment("Wrist", elbowGO.transform,
                                               new Vector3(0, 1f, 0), new Vector3(0.2f,0.7f,0.2f));

        shoulder = shoulderGO.transform;
        elbow    = elbowGO.transform;
        wrist    = wristGO.transform;
    }

    void Update() {
        // Controles independientes por segmento
        if (Input.GetKey(KeyCode.Q)) shoulder.Rotate(Vector3.up   * rotSpeed * Time.deltaTime);
        if (Input.GetKey(KeyCode.E)) shoulder.Rotate(Vector3.down  * rotSpeed * Time.deltaTime);
        if (Input.GetKey(KeyCode.A)) elbow.Rotate(Vector3.right   * rotSpeed * Time.deltaTime);
        if (Input.GetKey(KeyCode.D)) elbow.Rotate(Vector3.left    * rotSpeed * Time.deltaTime);
        if (Input.GetKey(KeyCode.Z)) wrist.Rotate(Vector3.forward * rotSpeed * Time.deltaTime);
        if (Input.GetKey(KeyCode.X)) wrist.Rotate(Vector3.back    * rotSpeed * Time.deltaTime);
    }

    GameObject CreateSegment(string name, Transform parent, Vector3 localPos, Vector3 scale) {
        GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
        go.name = name;
        if (parent != null) go.transform.SetParent(parent);
        go.transform.localPosition = localPos;
        go.transform.localScale    = scale;
        return go;
    }
}
```

---

## 5. Curvas de Bézier (requisitos 7, 8, 9)

### 5.1 La fórmula matemática

Una curva de Bézier cúbica se define con **4 puntos de control** (P0, P1, P2, P3) y un parámetro `t` que va de 0 a 1:

```
B(t) = (1-t)³·P0  +  3(1-t)²t·P1  +  3(1-t)t²·P2  +  t³·P3
```

Los **coeficientes** `(1-t)³`, `3(1-t)²t`, `3(1-t)t²`, `t³` se llaman **polinomios de Bernstein** y siempre suman 1. Esto garantiza que la curva siempre pasa exactamente por P0 (cuando t=0) y por P3 (cuando t=1), mientras que P1 y P2 son puntos de control que atraen la curva sin que esta pase por ellos.

Para calcular un punto en la curva, se sustituye el valor de `t`:

```
t = 0.0 → B(0)   = P0                    (inicio de la curva)
t = 0.5 → B(0.5) = 0.125·P0 + 0.375·P1 + 0.375·P2 + 0.125·P3
t = 1.0 → B(1)   = P3                    (fin de la curva)
```

### 5.2 Implementación básica (requisito 7)

```csharp
// BezierCurve.cs
using UnityEngine;

public class BezierCurve : MonoBehaviour {

    // Los 4 puntos de control (se asignan en el Inspector)
    public Transform P0, P1, P2, P3;
    public int resolution = 50;       // cuántos segmentos dibuja la línea

    // Evalúa la curva en el parámetro t (0 ≤ t ≤ 1)
    public Vector3 Evaluate(float t) {
        float u  = 1f - t;
        float t2 = t * t;
        float t3 = t2 * t;
        float u2 = u * u;
        float u3 = u2 * u;

        return u3        * P0.position
             + 3*u2*t    * P1.position
             + 3*u*t2    * P2.position
             + t3        * P3.position;
    }

    // Dibuja la curva en Scene View con Gizmos
    void OnDrawGizmos() {
        if (P0 == null || P1 == null || P2 == null || P3 == null) return;

        Gizmos.color = Color.green;
        Vector3 prev = Evaluate(0f);

        for (int i = 1; i <= resolution; i++) {
            float   t    = i / (float)resolution;
            Vector3 curr = Evaluate(t);
            Gizmos.DrawLine(prev, curr);
            prev = curr;
        }

        // Dibuja los puntos de control
        Gizmos.color = Color.red;
        Gizmos.DrawSphere(P0.position, 0.1f);
        Gizmos.DrawSphere(P3.position, 0.1f);
        Gizmos.color = Color.yellow;
        Gizmos.DrawSphere(P1.position, 0.08f);
        Gizmos.DrawSphere(P2.position, 0.08f);

        // Líneas de control
        Gizmos.color = Color.gray;
        Gizmos.DrawLine(P0.position, P1.position);
        Gizmos.DrawLine(P3.position, P2.position);
    }
}
```

### 5.3 Encadenar N curvas (requisito 8)

Para unir dos curvas de forma suave se necesita **continuidad C1**: el primer punto de control de la curva siguiente debe ser el reflejo simétrico del último punto de control de la curva anterior, respecto al punto de unión.

```
Si la curva A termina en:  A_P2 ── A_P3
La curva B debe empezar:   B_P0 ── B_P1
Condición C1:              B_P0 = A_P3   (mismo punto)
                           B_P1 = 2·A_P3 - A_P2  (reflejo)
```

```csharp
// BezierSpline.cs — N curvas encadenadas
using System.Collections.Generic;
using UnityEngine;

public class BezierSpline : MonoBehaviour {

    // Lista de puntos de control: 4 + 3*(N-1) puntos para N curvas
    // (cada curva añade 3 puntos nuevos, compartiendo el último del anterior)
    public List<Vector3> controlPoints = new List<Vector3>();

    void Reset() {
        // Inicializar con una curva de ejemplo
        controlPoints = new List<Vector3> {
            new Vector3(0,0,0), new Vector3(1,1,0),
            new Vector3(2,1,0), new Vector3(3,0,0)
        };
    }

    // Número de segmentos cúbicos
    public int CurveCount => (controlPoints.Count - 1) / 3;

    // Evalúa un punto de la spline completa. t va de 0 a CurveCount
    public Vector3 Evaluate(float t) {
        int   segIndex = Mathf.Min((int)t, CurveCount - 1);
        float localT   = t - segIndex;
        int   i        = segIndex * 3;

        return EvaluateSegment(controlPoints[i],   controlPoints[i+1],
                               controlPoints[i+2], controlPoints[i+3], localT);
    }

    Vector3 EvaluateSegment(Vector3 p0, Vector3 p1,
                            Vector3 p2, Vector3 p3, float t) {
        float u = 1f - t;
        return u*u*u*p0 + 3*u*u*t*p1 + 3*u*t*t*p2 + t*t*t*p3;
    }

    // Añadir un segmento nuevo manteniendo continuidad C1
    public void AddSegment() {
        int   n    = controlPoints.Count;
        Vector3 last   = controlPoints[n-1];
        Vector3 prevCP = controlPoints[n-2];
        Vector3 tangent = last - prevCP;       // dirección de llegada

        // Nuevo punto de control = reflejo → tangente continua
        controlPoints.Add(last + tangent);
        controlPoints.Add(last + tangent * 2f);
        controlPoints.Add(last + tangent * 3f);
    }

    void OnDrawGizmos() {
        Gizmos.color = Color.cyan;
        int steps = CurveCount * 30;
        Vector3 prev = Evaluate(0f);
        for (int i = 1; i <= steps; i++) {
            float   t    = i / (float)steps * CurveCount;
            Vector3 curr = Evaluate(t);
            Gizmos.DrawLine(prev, curr);
            prev = curr;
        }
    }
}
```

### 5.4 Objeto moviéndose sobre la curva (requisito 9)

```csharp
// FollowBezier.cs — mueve un objeto a lo largo de una BezierSpline
using UnityEngine;

public class FollowBezier : MonoBehaviour {

    public BezierSpline spline;
    public float speed = 1f;           // unidades por segundo
    public bool  loop  = true;         // volver al inicio al terminar
    public bool  orientToPath = true;  // rotar el objeto según la dirección

    float t = 0f;   // parámetro actual (0 a CurveCount)

    void Update() {
        if (spline == null) return;

        t += speed * Time.deltaTime;

        if (loop) {
            t %= spline.CurveCount;
        } else {
            t = Mathf.Clamp(t, 0f, spline.CurveCount);
        }

        // Posición en la curva
        transform.position = spline.Evaluate(t);

        // Orientación: mira hacia donde va
        if (orientToPath) {
            float   dt  = 0.01f;
            Vector3 fwd = spline.Evaluate(t + dt) - spline.Evaluate(t);
            if (fwd.magnitude > 0.001f) {
                transform.rotation = Quaternion.LookRotation(fwd.normalized);
            }
        }
    }
}
```

---

## 6. Sistema de partículas (requisito 10)

### ¿Qué es un sistema de partículas?

Un sistema de partículas es un conjunto de objetos pequeños (partículas) con comportamiento simple e independiente. Cada partícula tiene:

- **Posición** — dónde está
- **Velocidad** — hacia dónde se mueve y a qué velocidad
- **Tiempo de vida** — cuántos segundos existe antes de desaparecer
- **Color/tamaño** — puede cambiar con el tiempo (fade out, shrink)

El sistema las **emite** continuamente desde un punto o área de emisión, las **actualiza** cada frame (movimiento, gravedad, decaimiento), y las **destruye** cuando su tiempo de vida llega a cero.

### Implementación básica

```csharp
// ParticleSystem básico propio (sin usar el PS de Unity)
using System.Collections.Generic;
using UnityEngine;

public class BasicParticleSystem : MonoBehaviour {

    // --- Datos de una partícula individual ---
    class Particle {
        public Vector3 position;
        public Vector3 velocity;
        public float   lifetime;
        public float   maxLifetime;
        public Color   startColor;
        public float   startSize;
        public GameObject go;

        public float LifeRatio => lifetime / maxLifetime;  // 1=nuevo, 0=muerto
    }

    // --- Parámetros del emisor (configurables en Inspector) ---
    [Header("Emisión")]
    public int   maxParticles    = 100;
    public float emissionRate    = 20f;   // partículas por segundo
    public float particleLifetime = 2f;

    [Header("Movimiento")]
    public Vector3 initialVelocity = new Vector3(0, 3, 0);
    public float   velocitySpread  = 1f;  // dispersión aleatoria
    public Vector3 gravity         = new Vector3(0, -2f, 0);

    [Header("Apariencia")]
    public Color   startColor = Color.yellow;
    public Color   endColor   = new Color(1,0,0,0); // rojo transparente
    public float   startSize  = 0.2f;
    public float   endSize    = 0f;
    public GameObject particlePrefab;

    // --- Estado interno ---
    List<Particle> particles    = new List<Particle>();
    float          emitTimer    = 0f;

    void Update() {
        // 1. Emitir nuevas partículas
        emitTimer += Time.deltaTime;
        float interval = 1f / emissionRate;
        while (emitTimer >= interval && particles.Count < maxParticles) {
            emitTimer -= interval;
            EmitParticle();
        }

        // 2. Actualizar y eliminar partículas muertas
        for (int i = particles.Count - 1; i >= 0; i--) {
            Particle p = particles[i];
            p.lifetime -= Time.deltaTime;

            if (p.lifetime <= 0f) {
                Destroy(p.go);
                particles.RemoveAt(i);
                continue;
            }

            // Física simple: velocidad + gravedad
            p.velocity  += gravity * Time.deltaTime;
            p.position  += p.velocity * Time.deltaTime;
            p.go.transform.position = p.position;

            // Interpolar color y tamaño con el tiempo de vida restante
            float ratio = p.LifeRatio;
            p.go.GetComponent<Renderer>().material.color =
                Color.Lerp(endColor, startColor, ratio);
            float size = Mathf.Lerp(endSize, startSize, ratio);
            p.go.transform.localScale = Vector3.one * size;
        }
    }

    void EmitParticle() {
        Particle p = new Particle();
        p.position    = transform.position;
        p.lifetime    = particleLifetime;
        p.maxLifetime = particleLifetime;
        p.startColor  = startColor;
        p.startSize   = startSize;

        // Velocidad inicial con dispersión aleatoria
        p.velocity = initialVelocity + new Vector3(
            Random.Range(-velocitySpread, velocitySpread),
            Random.Range(-velocitySpread * 0.5f, velocitySpread * 0.5f),
            Random.Range(-velocitySpread, velocitySpread)
        );

        p.go = particlePrefab != null
             ? Instantiate(particlePrefab, p.position, Quaternion.identity)
             : GameObject.CreatePrimitive(PrimitiveType.Sphere);
        p.go.transform.localScale = Vector3.one * startSize;
        p.go.GetComponent<Collider>().enabled = false;

        particles.Add(p);
    }
}
```

---

## 7. Detección de colisiones (requisito 11)

### AABB — Axis-Aligned Bounding Box

El método más simple de detección de colisiones es el AABB: una caja sin rotación que envuelve cada objeto. Dos cajas colisionan si sus intervalos en los tres ejes se solapan simultáneamente:

```
Colisión ↔ (A.minX ≤ B.maxX AND A.maxX ≥ B.minX)  ← eje X
         AND (A.minY ≤ B.maxY AND A.maxY ≥ B.minY)  ← eje Y
         AND (A.minZ ≤ B.maxZ AND A.maxZ ≥ B.minZ)  ← eje Z
```

### Implementación — colisión cámara con objetos

```csharp
// CameraCollision.cs — evita que la cámara atraviese objetos
using UnityEngine;

public class CameraCollision : MonoBehaviour {

    public float  moveSpeed    = 5f;
    public float  colliderSize = 0.5f;    // radio de la cámara
    public LayerMask collidableLayers;    // qué capas son sólidas

    CharacterController controller;       // usa CharacterController para movimiento

    void Start() {
        controller = GetComponent<CharacterController>();
        if (controller == null) {
            controller = gameObject.AddComponent<CharacterController>();
            controller.radius = colliderSize;
            controller.height = 0.1f;     // cámara muy plana
        }
    }

    void Update() {
        float h = Input.GetAxis("Horizontal");
        float v = Input.GetAxis("Vertical");
        float y = 0f;
        if (Input.GetKey(KeyCode.Space))    y =  1f;
        if (Input.GetKey(KeyCode.LeftShift)) y = -1f;

        Vector3 move = transform.right   * h
                     + transform.up      * y
                     + transform.forward * v;

        // CharacterController resuelve colisiones automáticamente
        controller.Move(move * moveSpeed * Time.deltaTime);
    }
}

// --- Alternativa manual con AABB ---
public class ManualAABBCollision : MonoBehaviour {

    public float moveSpeed = 5f;
    Bounds myBounds;

    void Update() {
        Vector3 move = new Vector3(
            Input.GetAxis("Horizontal"),
            0,
            Input.GetAxis("Vertical")
        ) * moveSpeed * Time.deltaTime;

        // Calcular bounds de la cámara
        myBounds = new Bounds(transform.position, Vector3.one * 0.5f);

        // Comprobar colisión con todos los objetos etiquetados como "Solid"
        bool blocked = false;
        foreach (Collider col in Physics.OverlapBox(
                    transform.position + move, Vector3.one * 0.25f)) {
            if (col.gameObject != this.gameObject) {
                blocked = true;
                break;
            }
        }

        if (!blocked) transform.Translate(move, Space.World);
    }

    // Visualizar bounds en Scene View
    void OnDrawGizmos() {
        Gizmos.color = Color.green;
        Gizmos.DrawWireCube(transform.position, Vector3.one * 0.5f);
    }
}
```

---

## 8. Plan de implementación

### Orden recomendado y tiempo estimado

| Orden | Requisitos | Bloque | Tiempo estimado |
|-------|-----------|--------|-----------------|
| 1º | 1, 2 | Carga de modelos | 1–2 horas |
| 2º | 3, 4, 5 | Iluminación + shaders | 3–4 horas |
| 3º | 6 | Jerarquías | 1–2 horas |
| 4º | 7, 8, 9 | Curvas de Bézier | 3–5 horas |
| 5º | 10, 11 | Partículas + colisiones | 2–3 horas |

### Controles de teclado sugeridos

| Tecla | Función |
|-------|---------|
| `WASD` | Mover cámara / personaje |
| `Q / E` | Subir / bajar cámara o rotar hombro |
| `A / D` | Rotar codo |
| `Z / X` | Rotar muñeca |
| `R` | Rotar luz alrededor del objeto |
| `+/-` | Aumentar/disminuir intensidad de luz |
| `1 / 2 / 3` | Cambiar tipo de luz activa |
| `Espacio` | Activar emisor de partículas |

### Estructura de carpetas recomendada en Unity

```
Assets/
  Models/          → archivos .obj o .fbx
  Textures/        → imágenes .png o .jpg
  Materials/       → materiales con shaders
  Shaders/         → tus shaders Gouraud y Phong (.shader)
  Scripts/
    Lighting/      → LightController.cs
    Bezier/        → BezierCurve.cs, BezierSpline.cs, FollowBezier.cs
    Particles/     → BasicParticleSystem.cs
    Collision/     → CameraCollision.cs
    Hierarchy/     → HierarchyArm.cs
  Scenes/          → tu escena principal
```

---

*Guía preparada para Assignment 3 — Computer Graphics, DCC/FCUP*
*Prof. Verónica Orvalho — veronica.orvalho@dcc.fc.up.pt*