# Análisis de sistemas de potencia con Python y VeraGrid

Ocho estudios de sistemas de potencia con [VeraGrid](https://github.com/SanPen/VeraGrid), de Santiago Peñate Vera.

| Carpeta | Estudio |
|---|---|
| [03-sistema-9-nodos](03-sistema-9-nodos) | Flujo de carga AC y DC: sistema IEEE de 9 nodos |
| [04-variacion-de-parametros](04-variacion-de-parametros) | Límites de reactiva, SVC, taps y transformadores en paralelo |
| [05-sistemas-radiales](05-sistemas-radiales) | Red de 13,2 kV balanceada y desbalanceada, perfiles de 24 h |
| [06-medidas-operativas](06-medidas-operativas) | Reconfiguración y restauración |
| [07-cortocircuito](07-cortocircuito) | Análisis de cortocircuito |
| [08-reles-de-distancia](08-reles-de-distancia) | Coordinación de relés de distancia |
| [09-reles-de-sobrecorriente](09-reles-de-sobrecorriente) | Coordinación de relés de sobrecorriente |
| [10-armonicos](10-armonicos) | Armónicos y filtros |

La carpeta `redes` tiene los modelos `.veragrid`, que se pueden abrir en la interfaz gráfica.

## Cómo ejecutarlo

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

Abre cualquier notebook y elige el kernel `.venv`.

## Alcance y fuentes

- Los sistemas de prueba y los valores marcados como *referencia* provienen de ejercicios de laboratorio universitario
  resueltos en DIgSILENT PowerFactory, incluidos resultados obtenidos por otras personas.
- `referencia-pandapower` contiene tablas de resultados calculados con pandapower, usadas para comparar.
- Los parámetros que no estaban disponibles se ajustaron a esos valores y se señalan en cada notebook; en esos casos la
  coincidencia no es una validación independiente.
- El código se desarrolló y verificó con apoyo de un asistente de IA.
- Es material de aprendizaje; no sustituye un estudio de ingeniería.
