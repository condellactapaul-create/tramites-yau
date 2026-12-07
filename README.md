# Trámites Yau · SENATI PIAD-528

Prototipo académico de gestión de trámites. Un ciudadano registra una solicitud y consulta su estado con un código. Un modelo entrenado sugiere prioridad crítica o normal. El operador revisa la sugerencia y los cambios de estado generan alertas dentro del portal. La demo usa datos ficticios.

## Arranque local

Descarga y descomprime **Tramites-Yau-GitHub.zip**, que incluye el código fuente, el modelo entrenado y las pruebas. Con Python 3.12, abre una terminal en la carpeta extraída.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-lock.txt
python configurar_env.py
python -m flask --app tramites_yau init-db
python run.py
```

Abre la portada en http://127.0.0.1:5000/. El configurador imprime las credenciales ficticias de la demo local al crear el archivo de configuración. Para ensayar sin navegador, ejecuta `python demo_casos.py`. Para correr las pruebas, ejecuta `python -m pytest -q`.

## Demostración al profesor

1. Registra un **Reclamo de servicio** ficticio con **2 días** de plazo e impacto **Alto**. Guarda el código del expediente.
2. Ingresa como operador. En **Bandeja**, revisa la prioridad sugerida y el estado del trámite. El operador puede confirmar o corregir la prioridad.
3. Abre **Seguir mi trámite** con el código en otra ventana. Como operador, cambia el estado a **En revisión**. El seguimiento abierto muestra la alerta cuando se actualiza.
4. Para comparar, registra una **Constancia municipal** con **20 días** y riesgo **Bajo**. Desde el menú **Modelo** puedes explicar la evaluación del clasificador.

## Cómo funciona el modelo

El árbol de decisión es un modelo supervisado de scikit-learn que aprendió de 480 trámites sintéticos etiquetados. Las entradas son el tipo de trámite, los días restantes y el riesgo. El modelo incluido predice al registrar el trámite. Claude Code ayudó a escribir el proyecto y la predicción se ejecuta en Python.

Para volver a entrenar, ejecuta `python -m ml.entrenar`. Con 96 casos reservados para prueba se obtuvo precisión crítica de 78,26 %, recall de 54,55 % y F1 de 64,29 %. El modelo detectó 18 de 33 casos críticos de la prueba sintética. La prioridad la confirma el personal. La selección de currículos se menciona en el título del enunciado y su alcance sigue pendiente de confirmar.

## Publicar una demo web

1. Este repositorio incluye un `render.yaml` que descomprime el proyecto durante la compilación.
2. Inicia sesión en Render, selecciona **New → Blueprint** y conecta ese repositorio. El archivo `render.yaml` ya define el servicio web Free, el comando de arranque y la generación de la clave de sesión.
3. Cuando aparezca `DEMO_OPERADOR_CLAVE`, elige una contraseña exclusiva para esta demo. Render la guarda como variable de entorno. El usuario de operador es `operador.demo`.
4. Cuando el servicio esté activo, abre el enlace público `.onrender.com`. Comparte ese enlace con el profesor y, si necesita revisar la bandeja, envíale la contraseña de demostración por privado.

El plan Free usa almacenamiento temporal. Al reiniciarse, los expedientes y adjuntos cargados pueden perderse. Si la demo estuvo inactiva, la primera visita puede demorar mientras arranca. En la demo pública, registra solo datos de prueba.
