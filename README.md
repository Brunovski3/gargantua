# gargantua

Simulação interativa de um buraco negro supermassivo em WebGL2 e WebAudio, empacotada em um único arquivo HTML sem dependências externas.

## Contexto

Criei esse projeto como embaixador da Google ao receber acesso de preview ao Gemini 4 Carbon para testes. A ideia era testar o modelo em um desafio gráfico e físico completo de oneshot — raytracing relativístico em GLSL, pós-processamento HDR e síntese de áudio procedural rodando direto no navegador a partir de um único `index.html`. Depois fui refinando a física, os shaders e a interface mantendo a mesma estrutura de arquivo único.

## O que a simulação faz

- **Métrica de Schwarzschild–Kerr em tempo real**: começa em `Spin a* = 0,00` (Schwarzschild, `ISCO = 3,00 Rₛ`) e vai até `0,99` (Kerr extremo, sombra assimétrica em D, arrasto de referencial de Lense–Thirring e `ISCO` dinâmico pela solução de Bardeen–Press–Teukolsky).
- **Disco volumétrico de Novikov–Thorne**: transferência radiativa 3D com filamentos MRI espiralados, coroa translúcida, poeira na borda externa, fluxo de queda dentro do ISCO e jatos polares de Blandford–Znajek acima de `a* > 0,42`.
- **Óptica relativística**: anel de fótons 360°, aberração relativística e expansão da sombra pelo tetrad local durante o mergulho, bloom HDR com filtro de Karis e tonemapping ACES.
- **Espectros**: `Cinema`, `Físico` (Doppler completo), `EHT` (mapa de temperatura de brilho estilo 230 GHz) e `Frio`.
- **Áudio procedural**: órgão e drone sintetizados em WebAudio acoplados ao mergulho, ao spin e à dilatação temporal (`γ`).

## Controles

| Ação | Mouse / Touch | Teclado |
|---|---|---|
| Orbitar câmera | Arrastar | Setas |
| Aproximar / afastar | Scroll / pinça | `+` / `-` |
| Mergulhar rumo ao horizonte e liberar pulso | Segurar | `Espaço` |
| Trocar espectro | Botões na barra | `1` a `4` |
| Alternar órbita automática | Botão `Órbita` | `O` |
| Redefinir visão | — | `R` |
| Ocultar / mostrar interface | Botão `Ocultar` | `H` |

## Como rodar

Basta abrir o `index.html` em um navegador com WebGL2 habilitado (Chrome, Firefox ou Edge com aceleração de hardware ativa). Se preferir servir localmente:

```bash
python3 -m http.server 8000
```
