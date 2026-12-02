# Sistema de recomendação de filmes com precisão e diversidade

Projeto acadêmico de recomendação de filmes que investiga o equilíbrio entre a relevância das recomendações e a diversidade do catálogo apresentado. O experimento principal combina NCF e EASE e avalia re-ranking por MMR e por programação linear; uma interface Streamlit independente permite explorar um catálogo de filmes.

## Sobre o projeto

Sistemas de recomendação frequentemente priorizam itens com maior probabilidade de corresponder ao histórico do usuário. Isso pode concentrar as listas em filmes populares ou semelhantes entre si. Este projeto estuda formas de preservar a precisão do ranqueamento enquanto amplia a diversidade intra-lista e a cobertura do catálogo.

O experimento de recomendação está implementado no notebook. A interface gráfica não consome as recomendações ou os modelos treinados pelo notebook: ela carrega um catálogo próprio e oferece busca e filtro por avaliação.

## Objetivos

### Objetivo geral

Investigar experimentalmente estratégias de recomendação e re-ranking que conciliem precisão, diversidade das listas e exposição de itens do catálogo.

### Objetivos específicos

- Treinar e avaliar um modelo Neural Collaborative Filtering (NCF) no MovieLens 100K.
- Comparar NCF com EASE e combinar os escores de relevância dos dois modelos.
- Avaliar re-ranking por MMR com similaridade entre itens e um componente de nicho.
- Comparar MMR com uma formulação global de alocação por programação linear.
- Selecionar hiperparâmetros usando fatias cronológicas de validação e relatar métricas no conjunto de teste.
- Disponibilizar uma interface de navegação para o catálogo em `results/filmes_encontrados.txt`.

## Tecnologias utilizadas

Identificadas no código e nos metadados do notebook:

- **Linguagem:** Python. O metadado do notebook registra Python 3.11.9 e o kernel `Python 3.11 (recsys)`.
- **Modelagem e dados:** Microsoft Recommenders (`recommenders`), PyTorch, pandas e NumPy.
- **Avaliação e otimização:** SciPy (matrizes esparsas, estatística e `linprog`), scikit-learn (similaridade cosseno) e PuLP.
- **Interface:** Streamlit.
- **Dados experimentais:** MovieLens 100K, carregado pelo pacote `recommenders`, e CSVs locais versionados.
- **Ambiente interativo:** Jupyter Notebook.

Não há manifesto de dependências nem versões fixadas no repositório. As saídas do notebook registram GLPK como solver; o executável não está incluído. A seção 10.4b do notebook traz instruções específicas para configurar o GLPK e descreve o HiGHS via SciPy como alternativa.

## Arquitetura e funcionamento

### Experimento de recomendação

O notebook carrega o MovieLens 100K por meio do pacote `recommenders`, separa interações cronologicamente e filtra do conjunto de avaliação usuários e itens ausentes no respectivo treino. Em seguida, prepara os dados para o NCF/NeuMF e calcula métricas de ranqueamento.

Nas etapas posteriores, o notebook:

1. calcula escores EASE e combina-os com os escores NCF após normalização por percentil;
2. estima similaridade item-item e um componente `NicheScore`;
3. avalia re-ranking MMR e uma alocação global por programação linear/GLPK;
4. escolhe configurações usando duas fatias cronológicas de validação (frações 0,80 e 0,85);
5. aplica a configuração selecionada ao treino completo e relata métricas no teste.

O notebook contém células e saídas salvas, incluindo os resultados documentados abaixo. Executá-lo novamente não é uma operação somente de leitura: as células gravam arquivos CSV com caminhos relativos ao diretório de trabalho.

### Interface gráfica

`src/interface/interface_grafica_filmes.py` é uma aplicação Streamlit independente. Lê `filmes_encontrados.txt` como texto delimitado por `|`, com campos de busca, ano, identificador, título, data de lançamento, avaliação, URL do pôster e sinopse. Permite pesquisar títulos, filtrar pela nota e abrir detalhes.

A porcentagem apresentada como “relevante” é calculada pela interface como `vote_average * 10`; não é um escore produzido pelo modelo de recomendação. O botão “Assistir Agora” apenas exibe uma mensagem e não inicia reprodução de vídeo.

## Estrutura do projeto

Estrutura real após a reorganização:

```text
recommendation-diversity-niche/
├── README.md
├── LICENSE
├── src/
│   └── interface/
│       └── interface_grafica_filmes.py
├── notebooks/
│   └── ncf_movielens_diversidade_v7_precisao.ipynb
├── data/
│   ├── train/
│   │   ├── train.csv
│   │   ├── train_fit_08.csv
│   │   └── train_fit_085.csv
│   ├── validation/
│   │   ├── val_08.csv
│   │   ├── val_08_full.csv
│   │   ├── val_085.csv
│   │   └── val_085_full.csv
│   └── test/
│       ├── test.csv
│       └── test_full.csv
└── results/
    └── filmes_encontrados.txt
```

- `src/interface/`: código da aplicação gráfica.
- `notebooks/`: experimento interativo de NCF, EASE e re-ranking.
- `data/train/`: treino principal e treinos das duas fatias de validação.
- `data/validation/`: conjuntos de interações e arquivos expandidos de validação.
- `data/test/`: conjuntos de interações e arquivo expandido de teste.
- `results/`: catálogo usado pela interface. Apesar do nome do diretório, esse arquivo é um catálogo de filmes, não uma saída produzida pelo notebook.

## Bases de dados e experimentos

O notebook seleciona `MOVIELENS_DATA_SIZE = '100k'` e usa `python_chrono_split` para dividir cronologicamente as interações. A divisão principal usa fração de treino 0,75. A validação posterior usa duas frações, 0,80 e 0,85, sobre o conjunto de treino principal. Em cada divisão, o código remove do conjunto de avaliação usuários e itens que não aparecem no respectivo treino.

Os CSVs com sufixo `_full` têm uma coluna `test_batch`, ao contrário dos CSVs de interações. São arquivos expandidos de avaliação full-ranking que o `NCFDataset` cria para comparar itens-alvo com candidatos não observados; não são apenas versões reduzidas dos conjuntos originais.

Contagens verificadas nos arquivos atuais:

| Arquivo(s) | Registros (sem cabeçalho) |
|---|---:|
| `data/train/train.csv` / `data/test/test.csv` | 74.992 / 24.891 |
| `data/test/test_full.csv` | 2.513.991 |
| `data/train/train_fit_08.csv` / `data/validation/val_08.csv` | 60.013 / 14.931 |
| `data/validation/val_08_full.csv` | 1.508.031 |
| `data/train/train_fit_085.csv` / `data/validation/val_085.csv` | 63.760 / 11.196 |
| `data/validation/val_085_full.csv` | 1.130.796 |

Os arquivos de interações têm colunas `userID`, `itemID`, `rating` e `timestamp`. Os arquivos `_full` têm `userID`, `itemID`, `rating` e `test_batch`.

`results/filmes_encontrados.txt` é um catálogo distinto dos dados de avaliação do MovieLens. Seu conteúdo mostra metadados de filmes e URLs de pôsteres no domínio `image.tmdb.org`; a origem e o processo de geração do catálogo não estão documentados.

## Instalação e configuração

- Use Python **3.11** para corresponder ao kernel registrado no notebook; o metadado reporta a versão 3.11.9.
- Configure um ambiente com as bibliotecas listadas em **Tecnologias utilizadas** e Jupyter para executar o notebook.
- O repositório não contém `requirements.txt`, `pyproject.toml`, `environment.yml` ou outro manifesto que fixe versões ou forneça um comando de instalação reproduzível.
- Para a etapa de programação linear, a seção 10.4b do notebook descreve a configuração do executável GLPK (`glpsol.exe` no Windows) e a alternativa HiGHS via SciPy. A disponibilidade e configuração do solver precisam ser verificadas no ambiente local.

## Como executar

### Interface gráfica

O código abre `filmes_encontrados.txt` relativamente ao diretório de trabalho atual. Para que essa referência aponte para o arquivo reorganizado, execute o Streamlit a partir de `results/`:

```powershell
Set-Location results
streamlit run ..\src\interface\interface_grafica_filmes.py
```

O aplicativo é independente do recomendador; não carrega os modelos nem as recomendações do notebook.

### Notebook

Abra `notebooks/ncf_movielens_diversidade_v7_precisao.ipynb` no VS Code com suporte a Jupyter ou em um ambiente Jupyter e selecione um kernel Python 3.11 com as dependências necessárias.

**Atenção aos caminhos:** as células do notebook usam nomes relativos como `./train.csv`, `./test.csv`, `./train_fit_08.csv` e `./val_08.csv`. O notebook carrega o MovieLens e gera esses CSVs durante a execução, mas não lê os conjuntos já organizados em `data/`. Assim, os artefatos versionados em `data/` não são automaticamente usados pelo notebook. O diretório de trabalho do kernel determina onde os arquivos serão gerados; ao executar a partir de `notebooks/`, os CSVs gerados ficarão nesse diretório, não nas subpastas de `data/`. O código não foi alterado para preservar a restrição de integridade.

As células de preparação e avaliação podem criar ou sobrescrever CSVs no diretório de trabalho. Preserve cópias dos dados versionados antes de executar; tempo de execução e disponibilidade do GLPK dependem do ambiente.

## Resultados e avaliação

O notebook avalia **Precision@K, Recall@K, MAP@K e NDCG@K**, além de **ILD** (diversidade intra-lista) e **cobertura do catálogo**. Também contém intervalos de confiança de 95% por bootstrap de usuários e comparações pareadas no teste.

A tabela reproduz os resultados presentes nas saídas salvas do notebook, para `K = 10` (valores arredondados). Não representa uma nova execução:

| Abordagem | Precision@10 | Recall@10 | MAP@10 | NDCG@10 | ILD | Cobertura |
|---|---:|---:|---:|---:|---:|---:|
| NCF puro | 0,1809 | 0,1018 | 0,1067 | 0,2019 | 0,6322 | 0,3826 |
| Blend NCF + EASE, sem re-ranking | 0,2461 | 0,1404 | 0,1552 | 0,2772 | 0,5980 | 0,3363 |
| Blend + MMR + NicheScore | 0,2448 | 0,1393 | 0,1435 | 0,2622 | 0,6232 | 0,3926 |
| Blend + ILP/GLPK + NicheScore | 0,2461 | 0,1392 | 0,1554 | 0,2768 | 0,6134 | 0,3713 |

Segundo as saídas salvas, MMR foi selecionado na validação como re-ranker final. Em relação ao blend sem re-ranking, a configuração MMR reduz ligeiramente a Precision@10 e aumenta ILD e cobertura. As saídas de bootstrap indicam que algumas diferenças entre abordagens combinadas estão dentro da incerteza amostral; consulte as células finais do notebook para os intervalos e comparações pareadas.

## Limitações e observações

- Não há manifesto de dependências, versões fixadas ou automação de execução. O notebook contém instruções pontuais de configuração do solver na seção 10.4b.
- O solver GLPK é citado nas saídas, mas não está incluído no repositório.
- Os caminhos relativos do notebook não foram atualizados para a nova localização dos CSVs; os CSVs guardados em `data/` não são lidos automaticamente pelo notebook.
- A interface exige que seu diretório de trabalho seja `results/` para localizar o catálogo sem alterar o código.
- Os resultados documentados são saídas já salvas no notebook; não foram recalculados nesta documentação.
- A origem e a atualização de `results/filmes_encontrados.txt` não estão descritas.
- A interface não usa o modelo NCF/EASE, não gera recomendações personalizadas e não reproduz filmes.

## Licença

O arquivo `LICENSE` declara a licença **MIT**, com copyright de Ageu Moraes, 2026. Consulte o arquivo para os termos completos.
