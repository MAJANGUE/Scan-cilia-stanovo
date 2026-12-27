# Ciliado3D (protótipo)

Aplicação Flask para deteção preliminar de objetos em imagens microscópicas, medidas 2D e visualização 3D **aproximada** por elipsoides.

## Funcionalidades
- Upload PNG/JPEG/WebP; análise local no navegador (sem enviar a imagem ao servidor).
- Segmentação por limiar e componentes conectadas; seleção de objetos.
- Área, comprimento e largura estimados em pixels; conversão opcional de comprimento para µm com calibração.
- Modelo elipsoidal rotativo com profundidade hipotética, não reconstrução tridimensional real.
- Exportação CSV.
- Exemplo sintético para testes.

## Limitações científicas
Não identifica géneros ou espécies de ciliados. A segmentação simples pode falhar em imagens complexas, células sobrepostas, iluminação irregular ou artefactos. O modelo 3D é **uma ilustração geométrica**, não uma medição de volume nem uma reconstrução real. Para reconstrução 3D real, seriam necessárias imagens em múltiplos planos ou ângulos, calibração e algoritmos adequados. Os resultados não constituem diagnóstico veterinário.

## Executar localmente
```bash
python -m venv .venv
# Ativar o ambiente virtual conforme o sistema operativo
pip install -r requirements.txt
python app.py
```
Abrir http://127.0.0.1:5000

## Publicar no GitHub e Vercel
1. Cria um repositório no GitHub chamado `ciliado3d`.
2. Carrega os **ficheiros e pastas extraídos** deste ZIP para a raiz do repositório (não apenas o ZIP).
3. Entra em https://vercel.com/new e escolhe **Import Git Repository**.
4. Seleciona o repositório e mantém o diretório raiz do projeto.
5. O projeto contém `app.py` com a instância Flask `app` e `requirements.txt`, detetáveis pelo runtime Python da Vercel. Seleciona o preset Flask se solicitado e não configures build/output personalizados.
6. Clica em **Deploy** e testa a página inicial e `/health`.

## Próximos passos de investigação
Recolher imagens anotadas por especialista, criar conjunto de validação independente, implementar calibração robusta, segmentação supervisionada e, para reconstrução 3D real, aquisição multi-foco ou multi-vista.
