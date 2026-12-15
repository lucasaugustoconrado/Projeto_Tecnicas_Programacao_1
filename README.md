# **Módulo: Técnicas de Programação I - Projeto Final - DS-PY-004**
## Análise Exploratória de Dados com Python, NumPy, Pandas e Git/GitHub

## 🎮 1. Sobre o Projeto

Simulamos o trabalho de uma equipe de dados que precisa apoiar uma **decisão de investimento em jogos**.  
Escolhemos duas bases públicas e sujas e respondemos a cinco perguntas estratégicas, cada uma terminando em uma **recomendação** com evidência, risco e o que ainda precisa ser validado.  
O foco é o **processo**: diagnosticar os problemas, tratar cada um com justificativa e não tratar correlação como causa.

As respostas estão no notebook [`notebooks/analise.ipynb`](notebooks/analise.ipynb).

![alt text](controles.jpg)

## 🎯 2. Perguntas de Pesquisa
**Perguntas definidas antes da análise:**

| # | Pergunta |
|---|---|
| **P1** | Qual gênero de jogo dá o maior retorno por título lançado? |
| **P2** | Qual região mais ganhou participação nas vendas mundiais nos últimos 10 anos da base (2007 a 2016)? |
| **P3** | Qual plataforma mais vendeu nos últimos 5 anos da base (2012 a 2016)? |
| **P4** | Qual modelo é mais consistente: jogo próprio do fabricante, de terceiros em 1 plataforma ou multiplataforma? |
| **P5** | Uma nota alta da crítica aumenta a chance de grande sucesso, e em quais gêneros? |

**Definições:** retorno típico = venda **mediana** por jogo; **hit** = 1 milhão de cópias ou mais; **nicho** = menos de 500 mil. A base mede cópias vendidas, não receita ou lucro.

---

## 👥 3. Equipe

1. **Lucas Augusto Conrado Gomes**
2. **Luís Fernando Mendes Pinheiro**  
3. **Marcelo Nunes de Oliveira**  

---

## 📊 4. Fontes de Dados e Dicionário de Colunas

### 4.1. Base Principal: Video Game Sales (`vgsales.csv`)
* **Origem:** [Kaggle — Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales) (extraída originalmente do portal VGChartz).
* **Recorte:** Jogos com mais de 100 mil cópias físicas vendidas entre **1980 e 2016** (~16.598 registros).

| Coluna | Tipo | Descrição |
|---|---|---|
| `Rank` | Numérica (Int) | Posição do jogo no ranking geral de vendas globais. |
| `Name` | Texto (String) | Título oficial do jogo. |
| `Platform` | Categórica | Sigla do console ou plataforma de lançamento (ex.: `PS2`, `X360`, `Wii`, `PC`). |
| `Year` | Numérica (Int) | Ano de lançamento do título na respectiva plataforma. |
| `Genre` | Categórica | Gênero principal do jogo (ex.: `Action`, `Sports`, `Role-Playing`, `Shooter`). |
| `Publisher` | Categórica | Empresa responsável pela publicação e distribuição do jogo. |
| `NA_Sales` | Numérica (Float) | Vendas na **América do Norte** (em milhões de unidades). |
| `EU_Sales` | Numérica (Float) | Vendas na **Europa** (em milhões de unidades). |
| `JP_Sales` | Numérica (Float) | Vendas no **Japão** (em milhões de unidades). |
| `Other_Sales` | Numérica (Float) | Vendas no **restante do mundo** (em milhões de unidades). |
| `Global_Sales` | Numérica (Float) | Soma total de vendas mundiais (em milhões de unidades). |

### 4.2. Base Auxiliar: Metacritic Games (`games.csv`)
* **Origem:** [Kaggle — Metacritic Games](https://www.kaggle.com/datasets/henrylin03/metacritic-games-user-reviews-and-metascores) (atualizada até 2022).
* **Recorte:** Notas médias consolidadas de críticos especializados e usuários.

| Coluna | Tipo | Descrição |
|---|---|---|
| `name` | Texto (String) | Nome do jogo catalogado no Metacritic (utilizado como chave de cruzamento). |
| `platform` | Categórica | Plataforma para a qual a avaliação foi registrada. |
| `release_date` | Texto (String) | Data de lançamento do jogo. |
| `summary` | Texto (String) | Descrição do jogo. |
| `metascore` | Numérica (Int) | Nota média ponderada da crítica especializada (escala de **0 a 100**). |
| `userscore` | Numérica/Texto | Nota média atribuída pelos jogadores (escala de **0 a 10**, contendo valores `'tbd'` quando há poucas avaliações). |

**Observação:** A coluna **Summary** será excluída, pois não é necessária para a análise e sua exclusão reduz consideravelmente o tamanho do arquivo. 

### 4.3 Base Auxiliar: Plataformas (`plataformas.csv`)
* **Origem:** Criação própria, com a ajuda de IA Generativa.
* **Recorte:** Plataformas de videogames cobertas pela base vgsales.

| Coluna | Tipo | Descrição |
|---|---|---|
| `vgsales` | Texto (String) | Nome da plataforma como aparece na base vgsales. |
| `metacritic` | Texto (String) | Nome da plataforma como aparece na base metacritic. |
| `fabricante` | Texto (String) | Publicadora da fabricante do console. |
| `data_de_lancamento` | Data(Date) | Data de lançamento do console em seu primeiro território(PC consideramos o primeiro jogo da plataforma na base vgsales). |
| `nome_plataforma_amigavel` | Texto (String) | Nome mais amigável da plataforma, para relatórios. |

### 4.4 Base Auxiliar: Jogos comercializados com console (`jogos_comercializado_com_console.csv`)
* **Origem:** Criação própria, com a ajuda de IA Generativa.
* **Recorte:** Jogos comercializados junto do console(em um bundle) tanto no lançamento como posteriormente na vida do console.

| Coluna | Tipo | Descrição |
|---|---|---|
| `Nome` | Texto (String) | Nome do jogo conforme base vgsales. |
| `Regiao` | Categórica | Região que a venda ocorreu(Quando for global também deixamos linha para as regiões individuais). |
| `Plataforma` | Categórica| Plataforma de lançamento, conforme base VGsales. |
---

## 📁 5. Estrutura do Repositório

```text
Projeto_Tecnicas_Programacao_1/
├── .gitignore                                  # Ignora arquivos temporários, caches e ambientes virtuais
├── README.md                                   # Documentação principal e guia de instalação
├── controles.jpg                               # Imagem para ilustração
├── dados/                                      
│   ├── vgsales.csv                             # Base original baixada do Kaggle
│   └── games.csv                               # Base original baixada do Kaggle com exclusão da coluna **Summary**
└── notebooks/
    └── analise.ipynb                           # Código completo, diagnóstico, gráficos e conclusões
```

---

## 🚀 6. Como Reproduzir a Análise

### Pré-requisitos
Antes de começar, certifique-se de ter instalado em seu computador:
1. **Python 3.9 ou superior** ([Baixar Python](https://www.python.org/downloads/) — *no Windows, marque a opção **"Add Python to PATH"** durante a instalação*);
2. **Git** ([Baixar Git](https://git-scm.com/downloads));
3. Um editor de código com suporte a Jupyter Notebooks, como o **VS Code** (com a extensão *Jupyter*) ou o próprio **JupyterLab**.

---

### Passo 1: Baixar o Projeto (Clonar o Repositório)
Abra o terminal (Prompt de Comando, PowerShell ou Terminal do Linux/Mac) e execute:

```bash
git clone https://github.com/lucasaugustoconrado/Projeto_Tecnicas_Programacao_1.git
cd Projeto_Tecnicas_Programacao_1
```
*(Caso não utilize Git, clique no botão verde **Code > Download ZIP** no topo desta página do GitHub, extraia a pasta e abra o terminal dentro dela).*

---

### Passo 2: Instalar as Bibliotecas Necessárias
Instale todas as dependências de análise de dados e visualização de uma só vez:

```bash
pip install pandas numpy matplotlib seaborn pyarrow jupyter
```

* **Para que serve cada pacote:**
  * `pandas` e `numpy`: manipulação de tabelas, limpeza e cálculos estatísticos vetorizados;
  * `matplotlib` e `seaborn`: geração dos gráficos exploratórios;
  * `pyarrow`: motor necessário para salvar e ler a base no formato `.parquet`;
  * `jupyter`: ambiente para executar o arquivo `.ipynb`.

---

### Passo 3: Conferir os Arquivos de Dados
Verifique se os dois arquivos originais estão dentro da pasta `dados/`:
* `dados/vgsales.csv`
* `dados/games.csv`

*(Caso não estejam no repositório devido ao tamanho, baixe-os gratuitamente pelos links do Kaggle na seção **Fontes de Dados** acima e coloque-os nessa pasta).*

---

### Passo 4: Executar o Notebook

* **Pelo VS Code:**
  1. Abra a pasta do projeto no VS Code;
  2. Abra o arquivo `notebooks/analise.ipynb`;
  3. No canto superior direito, clique em **Select Kernel > Python Environments > Python (versão instalada)**;
  4. Clique no botão **Run All** na barra superior do editor.

Ao final da execução, todos os cálculos e gráficos serão exibidos na tela.

---

## 📜 7. Licença e Créditos
Dados: pertencem aos seus autores originais (VGChartz e Metacritic) e foram obtidos via Kaggle, sob as licenças dos respectivos datasets (autores: gregorut e henrylin03). Consulte as páginas dos datasets para os termos de uso.  
Código e textos deste repositório: produzidos pelos integrantes do grupo para fins educacionais, na disciplina Técnicas de Programação I.
