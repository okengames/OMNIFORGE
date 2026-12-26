# OMNIFORGE: análise, arquitetura e criação livre

## Análise
O valor está no ciclo: construir → descrever o objeto com dados (peças, materiais, medidas) → avaliar → explicar como fazer.
A IA só lê o projeto; nunca escreve nele. Editar "qualquer coisa" é um objetivo de longo prazo: começamos por peças rígidas.

## Arquitetura
| Camada | Escolha | Porquê |
|---|---|---|
| Interface | React, TypeScript, Vite, Zustand | rápido e com tipos |
| 3D | Three.js com React Three Fiber | visualização e manipulação |
| Uniões/cortes  | Manifold (WASM) | booleanas robustas em malhas |
| CAD exato (mais tarde) | Open CASCADE via replicad/opencascade.js | filetes e STEP, num Web Worker |
| Backend  | Python com FastAPI, PostgreSQL | contas, versões, proxy da IA |
| IA  | API externa ou Ollama local, resposta em JSON validado | a chave fica no servidor |
| Simulação  | animação de juntas; Rapier para física | não é análise de resistência |

## Estrutura de pastas
`src/` (model, store, Viewport, App, styles).
Ao crescer: `apps/web/src/{editor,model,materials,ai,projects}`, `apps/api/app/{routes,services,db}`, `packages/schema`.

## Desafios técnicos
- Modelação livre ao nível do Blender é enorme; CAD paramétrico é outro problema.
- Comida, tecidos e eletrónica precisam de dados e simulações próprios.
- A IA não calcula resistência: cada afirmação deve ser marcada como calculada, estimada ou por testar.
- Custos variam por país e data: precisam de fonte ou de aviso.
- Desempenho e tamanho dos módulos WASM.

## Executar
1. Instale o Node.js LTS (nodejs.org).
2. Extraia o ZIP e abra um terminal na pasta `omniforge`.
3. `npm install`
4. `npm run dev`
5. Abra o endereço indicado (normalmente http://localhost:5173).

## Usar
Clique numa forma para a criar. W move, E roda, R escala. Ctrl+Z anula, Ctrl+D duplica, Delete elimina.
O trabalho fica guardado neste navegador; use Guardar para ter um ficheiro.

Desenhar forma: extrusão ou revolução de um contorno. Unir ou cortar: a segunda peça junta-se à selecionada ou é subtraída dela. Importar STL: em milímetros.

Vértices (V) e Faces (F): selecione a peça, clique no ponto ou na face e arraste as setas. Subdividir malha cria mais pontos.
