# Laboratorio de IA Local · Práctica 14

Documentación de la **Práctica 14 (Módulo 14: IA en tu ordenador: LM Studio y Ollama)** — **Grupo 4 (2.º ASIR)**.

## 🌐 Web publicada (GitHub Pages)

* [https://victorverjanozaragoza-ops.github.io/practica14/](https://victorverjanozaragoza-ops.github.io/practica14/)

## Resumen de resultados (Mac mini Apple M4 · 16 GB)

* **Pareja de modelos:** `Qwen3 1.7B Q4_K_M` y `Qwen3 4B Q4_K_M` (GGUF)
* **Memoria estimada (4 096 → 32 768 tokens):**
  * `Qwen3 1.7B Q4_K_M`: `1,47 GB` → `2,99 GB`
  * `Qwen3 4B Q4_K_M`: `2,82 GB` → `3,84 GB`
* **Velocidad media (Temp 0, Think OFF, 3 ejecuciones):**
  * `Qwen3 1.7B Q4_K_M`: **72,9 tok/s** (1.er token: **0,030 s**)
  * `Qwen3 4B Q4_K_M`: **34,8 tok/s** (1.er token: **0,056 s**)
* **Experimento del Grupo 4 (`Top P` 0,5 vs 1 a Temp 1):** `Top P = 0,5` mantiene coherencia; `Top P = 1` introduce dispersión y palabras inventadas.
