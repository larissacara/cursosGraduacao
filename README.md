# SENAC – Utilitários de Cursos (Coleta, PDF e RAG)

Este repositório contém scripts para coletar cursos do Senac SP, gerar um PDF em texto puro pronto para RAG e construir/consultar um índice vetorial de embeddings.

## Visão geral dos componentes

- Coleta (JSON): `senac_cursos.py`
  - Consulta a API pública do Senac SP e salva `cursos_filtrados.json`.
  - Guia: veja `README_senac_cursos.md`.

- PDF (texto puro com YAML e seções): `json_to_pdf.py`
  - Converte o JSON em um PDF com cabeçalhos YAML, seções marcadas e páginas por curso, ideal para RAG.
  - Guia: veja `README_json_to_pdf.md`.

- RAG (índice vetorial e consulta): `rag_index.py` e `rag_cli.py`
  - Constrói um índice FAISS com metadados por curso e consulta por similaridade.
  - Exemplo rápido:
    ```bash
    python rag_cli.py build --json cursos_filtrados.json --out rag_index
    python rag_cli.py query "Qual curso aborda Big Data e NoSQL?" --index rag_index --k 5
    ```

## Início rápido

1) Instale dependências:
```bash
pip install -r requirements.txt
```

2) Baixe os cursos (opcional, se já tiver um JSON):
```bash
python senac_cursos.py
```

3) Gere o PDF em texto puro (opcional, para auditoria humana):
```bash
python json_to_pdf.py
```

4) Construa o índice e consulte (RAG):
```bash
python rag_cli.py build --json cursos_filtrados.json --out rag_index
python rag_cli.py query "Quero cursos com NoSQL" --index rag_index --k 5
```

## Documentação detalhada

- Coleta: `README_senac_cursos.md`
- PDF (RAG-ready): `README_json_to_pdf.md`

## Observações

- As URLs relativas são convertidas para absolutas quando possível.
- O PDF é texto puro para facilitar chunking/recall via embeddings.


