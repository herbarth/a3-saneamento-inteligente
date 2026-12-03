# Saneamento Inteligente

**Eficiência de Custos, Reciclagem e Oportunidades de Emprego Verde no Brasil**

Projeto A3 da disciplina Análise de Dados e Big Data, Engenharia da Computação, UNIFACS, semestre 2026.2.  
Professor Eduardo Sidney da Silva Xavier.

O estudo analisa despesas de manejo de resíduos sólidos urbanos, recuperação de materiais e vínculos formais no setor de resíduos nos municípios brasileiros, com dados de 2024. As análises embasam recomendações para gestores municipais.

## Entregas

- [Relatório final em PDF](relatorios/Relatorio_A3_Saneamento_Inteligente.pdf)
- [Apresentação do projeto em PDF](apresentacao/Slides_A3_Saneamento_Inteligente.pdf)
- [Dashboard interativo](https://a3-saneamento-inteligente-brasil.streamlit.app/)
- [Vídeo de apresentação no YouTube](https://youtu.be/yIaW4tQfQ2E) · 4min56s
- [Planilha de análise](planilhas/Planilha_A3_Saneamento_Inteligente.xlsx)

[Conferência do edital e da checklist](docs/REQUISITOS_VERIFICADOS.md)

## Resultados de 2024

- **Cobertura da base.** A base integra 5.570 municípios em 56 colunas. Ao todo, 4.854 municípios responderam ao SINISA. Dois registros sinalizados ficaram fora do recorte principal de despesas e recuperação.
- **Despesas de manejo.** No recorte de 4.852 municípios, a mediana é R$ 69,17 por residente ao ano e R$ 262,05 por tonelada coletada. Valores extremos influenciam as médias.
- **Recuperação de resíduos.** A mediana da taxa municipal é 0% no recorte analítico. Entre os municípios com as duas massas informadas, a razão entre a massa total recuperada e a massa total coletada é 2,16%.
- **Emprego formal.** A RAIS registra 265.143 vínculos ativos no setor de resíduos nos municípios da base, dos quais 42.943 na recuperação de materiais. A RAIS conta vínculos ativos nos estabelecimentos. O trabalho informal fica fora desse recorte.

O estudo compara municípios em um único ano. As associações observadas orientam investigações e pilotos de gestão. Estimar efeitos de políticas públicas exigiria dados adicionais e um desenho de avaliação.

## Fontes e método

| Fonte | Informações utilizadas |
| --- | --- |
| [SINISA 2025](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa/resultados-sinisa/resultados-sinisa-2025) | Despesas, coleta e recuperação de resíduos, referência 2024 |
| [IBGE](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2024/) | Estimativas de população e códigos municipais do DOU de 29 de agosto de 2024 |
| [RAIS 2024](https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/estatisticas-trabalho/rais/rais-2024) | Vínculos ativos em 31 de dezembro e atividades da divisão 38 da CNAE |

A integração usa o código municipal. Os dados ausentes e os alertas de qualidade são preservados. A agregação da RAIS foi conferida com a divulgação oficial, incluindo os totais de todos os municípios da base. A EDA compara distribuições por porte e região e examina a sensibilidade dos resultados aos valores extremos.

- [Base municipal em CSV](data/processed/saneamento_municipios_2024_parcial.csv) · [Dicionário](docs/dicionario_dataset_completo.csv) · [Inventário das fontes](docs/inventario_fontes.csv)
- [Metodologia e decisões](docs/METODOLOGIA_E_DECISOES.md) · [Diagnóstico e recomendações](docs/DIAGNOSTICO_E_PRESCRICOES.md)
- [Notebook da análise](notebooks/01_primeira_execucao.ipynb) · [Validação da integração](evidencias/validacoes_etl.json)

## Reprodução

Com Python 3.12, instale as dependências e execute o painel com o CSV já disponível no repositório.

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Para refazer a extração, a integração e as análises a partir das fontes oficiais, execute os comandos a seguir. A extração completa da RAIS requer cerca de 1,6 GB para os microdados compactados e extraídos.

```bash
python scripts/preparar_dados.py --download --reprocessar-setorial
python scripts/eda_inicial.py
python scripts/diagnostico.py
python scripts/analisar_emprego_setorial.py
python scripts/testar_dashboard.py
```
