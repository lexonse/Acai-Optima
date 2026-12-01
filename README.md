# Otimização de Estoque Perecível na Cadeia do Açaí (PA) — Modelo EOQ com Deterioração Exponencial

Sistema full stack de apoio à decisão e motor simbólico em **SymPy** para determinação do ciclo ótimo de reposição de estoque de produtos altamente perecíveis, aplicado à cadeia produtiva do açaí em Belém/PA.

> **Projeto do 4º Semestre — Resolução Diferencial de Problemas**  
> **Instituição:** Centro Universitário do Estado do Pará (CESUPA)  
> **Curso:** Ciência da Computação  
> **Professor:** Pedro Girotto  
> **Autores:** Hermes Tupinambá e Carlos Garcia

---

## 1. Descrição do Projeto e Contexto (PBL)

Na cadeia logística do açaí no Pará, gestores enfrentam um conflito direto de custos: pedidos muito grandes reduzem a frequência de fretes, mas elevam drasticamente as perdas por deterioração; pedidos muito pequenos evitam desperdício, mas inflacionam o custo fixo de pedido e recebimento.

Este projeto modela esse problema real a partir da literatura de **EOQ (Economic Order Quantity) com deterioração exponencial**, atendendo a uma **Persona** (gestão operacional de cooperativa de polpa de açaí em Belém) com dois objetivos práticos:
* Minimizar o custo operacional total diário $C(T)$;
* Manter a **perda por deterioração abaixo de 6% do lote por ciclo** na operação em cadeia fria.

---

## 2. Modelagem Matemática

* **Variável de decisão:** tempo de ciclo de reposição $T$ (em dias), no domínio operacional fechado $T \in [T_{\min}, T_{\max}]$, com $0 < T_{\min} < T_{\max}$.
* **Dinâmica do estoque (EDO):** considerando demanda constante $D$ ($\text{kg/dia}$) e taxa de deterioração exponencial $\theta > 0$ ($\text{dia}^{-1}$), o nível de estoque $I(t)$ satisfaz:

$$I'(t) = -\theta I(t) - D, \quad I(T) = 0$$

* **Lote ótimo de reposição por ciclo:**

$$Q(T) = I(0) = \frac{D}{\theta}\left(e^{\theta T} - 1\right)$$

* **Função objetivo (custo total diário em R$/dia):** soma do custo fixo de pedido ($K$), custo de armazenagem ($h$) e custo direto da massa deteriorada ($c$):

$$C(T) = \frac{K}{T} + \frac{D(h + c\theta)}{\theta^2 T}\left(e^{\theta T} - \theta T - 1\right)$$

* **Otimização simbólica e garantias matemáticas (SymPy):**
  1. **Ponto crítico analítico:** a condição de primeira ordem $C'(T) = 0$ gera a equação transcendente $(\theta T - 1)e^{\theta T} = A - 1$, com $A = \frac{K\theta^2}{D(h + c\theta)}$, resolvida em forma fechada pelo ramo principal da função **$W_0$ de Lambert**;
  2. **Teste da segunda derivada:** verificação automática de $C''(T^*) > 0$ (concavidade estritamente voltada para cima, assegurando mínimo);
  3. **Análise de fronteira:** quando $T^* \notin [T_{\min}, T_{\max}]$, o motor avalia os extremos viáveis e seleciona a fronteira de menor custo;
  4. **Análise de sensibilidade:** cálculo das elasticidades de $T^*$ e $C^*$ em relação aos parâmetros operacionais ($D, K, c, h, \theta$).

---

## 3. Funcionalidades do Sistema

* **Cálculo de decisão ótima:** entrada de parâmetros pela Persona e retorno imediato de $T^*$, $Q(T^*)$, custo total diário, composição de custos e percentual de perda por ciclo.
* **Seção "Como a solução foi escolhida":** exibe na interface a justificativa matemática completa da recomendação — ponto crítico $T^*$, valor de $C(T^*)$, resíduo da primeira derivada $\vert{}C'(T^*)\vert{}$, sinal da segunda derivada $C''(T^*) > 0$, classificação (ponto interior ou fronteira ativa) e sensibilidade.
* **Persistência e histórico recuperável:** todos os cenários simulados são armazenados e podem ser consultados, comparados e recarregados.
* **Importação e exportação de dados:** suporte para carregar cenários estruturados em JSON e exportar resultados/histórico para auditoria.
* **Tratamento de erros e logs:** validação de domínio físico no backend e frontend (bloqueando valores inválidos como $D \le 0$, $\theta < 0$ ou $T_{\min} \ge T_{\max}$) com registro estruturado em logs.

---

## 4. Requisitos

* **Python:** 3.10 ou superior
* **Bibliotecas Python:** `sympy`, `numpy`, `matplotlib`, `reportlab` e framework da API (listados em `requirements.txt`)
* **Frontend:** Node.js 18+ e npm *(remova esta linha caso o frontend seja servido diretamente em HTML/CSS/JS estático)*
* **Git** para clonagem do repositório

---

## 5. Instalação e Execução

### 5.1. Clonar o repositório e configurar o ambiente Python

```bash
git clone [[https://github.com/](https://github.com/)<seu-usuario>/<nome-do-repositorio>.git](https://github.com/lexonse/Acai-Optima.git)
cd Acai-Optima

python -m venv .venv
```

Ative o ambiente virtual:

* **Windows (PowerShell):**
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
* **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```

Instale as dependências:

```bash
pip install -r requirements.txt
```

### 5.2. Executar o Backend (API + Motor SymPy)

```bash
# Exemplo FastAPI (ajuste conforme o arquivo principal do seu projeto):
uvicorn backend.main:app --reload --port 8000

# Exemplo Flask (caso utilize Flask, use este comando no lugar do acima):
# flask --app backend/app.py run --port 8000
```

### 5.3. Executar o Frontend

```bash
cd frontend
npm install
npm run dev
```

Acesse a aplicação no navegador em `http://localhost:5173` *(ajuste a porta conforme o servidor local utilizado)*.

---

## 6. Como Reproduzir os Experimentos com SymPy

Os experimentos numéricos, verificações simbólicas das derivadas, elasticidades e geração dos artefatos acadêmicos (gráficos, relatório PDF e slides) são 100% reprodutíveis via linha de comando.

### 6.1. Executar a suíte de experimentos verificados

Com o ambiente virtual ativado, execute:

```bash
python reproduce_experiments.py
```

O script carrega os cenários reais de `real_scenarios_para.json`, executa o motor simbólico em **SymPy** (Lambert $W_0$, checagem de $\vert{}C'(T^*)\vert{}$, $C''(T^*)$, fronteiras e sensibilidade) e grava a saída auditável em `experiments_verified_output.json`.

### 6.2. Gerar figuras, relatório em PDF e apresentação de slides

```bash
python generate_report_and_slides.py
```

### 6.3. Resultado de Referência Verificado (Cenário 1 — Polpa Refrigerada Pasteurizada, Safra Belém)

| Parâmetro / Métrica | Valor Verificado |
| :--- | :--- |
| **Entradas** | $D = 250\text{ kg/dia}$, $K = \text{R\$ } 420{,}00$, $c = \text{R\$ } 8{,}50/\text{kg}$, $h = \text{R\$ } 0{,}045/(\text{kg}\cdot\text{dia})$, $\theta = 0{,}045\text{ dia}^{-1}$ |
| **Ciclo ótimo ($T^*$)** | **$2{,}69\text{ dias}$** (`2.69201`) |
| **Lote ótimo ($Q(T^*)$)** | **$715{,}46\text{ kg}$** ($673{,}00\text{ kg}$ demanda + $42{,}46\text{ kg}$ perda no ciclo) |
| **Perda por deterioração** | **$5{,}93\%$ do lote/ciclo** ($15{,}77\text{ kg/dia}$) — **dentro da meta `< 6%`** |
| **Custo mínimo ($C(T^*)$)** | **$\text{R\$ } 305{,}86/\text{dia}$** (Pedido: R$ 156,02 \| Armazenagem: R$ 15,77 \| Deterioração: R$ 134,07) |
| **Verificação SymPy** | $\Vert{}C'(T^*)\Vert{} \approx 10^{-12}$ e $C''(T^*) = 44{,}8136 > 0$ (mínimo estrito) |
| **Elasticidades** | $E_{T^*, K} = +0{,}4804$, $E_{T^*, D} = -0{,}4804$, $E_{C^*, K} = +0{,}5101$, $E_{C^*, D} = +0{,}4899$ |

---

## 7. Exemplos de Uso e Importação/Exportação de Dados

### 7.1. Exemplo de simulação na interface

1. **Cenário ótimo interior (Safra Belém):** informe `D = 250`, `K = 420`, `c = 8.50`, `h = 0.045`, `theta = 0.045`, `T_min = 0.5`, `T_max = 7.0`. O sistema recomenda pedir **715,46 kg a cada 2,69 dias** e detalha a prova matemática na seção **"Como a solução foi escolhida"**.
2. **Simulação de fronteira ativa:** reduza `T_max` para `2.0` dias. O sistema identifica que $T^* = 2{,}69 > T_{\max}$ e recomenda automaticamente a fronteira $T = 2{,}0\text{ dias}$, atualizando custos e justificativa.
3. **Teste de validação:** informar `D = -50` ou `theta < 0` dispara mensagem de erro tratada na interface e registra a tentativa no log do backend.

### 7.2. Como importar dados

* **Pela interface web:** clique na opção **Importar Cenários (JSON)** e selecione o arquivo `real_scenarios_para.json` (ou outro JSON no mesmo esquema) para carregar os parâmetros automaticamente.
* **Via linha de comando / experimento:** edite ou adicione cenários em `real_scenarios_para.json` seguindo o esquema abaixo e execute `python reproduce_experiments.py`:

```json
{
  "name": "Polpa Refrigerada Pasteurizada - Safra Belém",
  "D": 250.0,
  "K": 420.0,
  "c": 8.5,
  "h": 0.045,
  "theta": 0.045,
  "T_min": 0.5,
  "T_max": 7.0
}
```

### 7.3. Como exportar dados

* **Pela interface web:** acesse o **Histórico de Simulações** e clique em **Exportar (JSON/CSV)** para baixar os cenários salvos com suas respectivas métricas ótimas, composição de custos e elasticidades.
* **Via experimentos SymPy:** a execução de `reproduce_experiments.py` exporta automaticamente todos os vetores de curva, diagnósticos simbólicos e sensibilidades para `experiments_verified_output.json`.

---

## 8. Estrutura de Arquivos e Banco de Dados

```text
├── backend/                          # API REST, motor SymPy, validação e logs
│   ├── main.py                       # Endpoints da API e tratamento global de erros
│   ├── optimizer.py                  # Motor simbólico EOQ (SymPy + Lambert W0)
│   ├── database.py                   # Persistência e consultas de histórico
│   └── logs/                         # Registros de execução e erros (app.log)
├── frontend/                         # Interface web da Persona e visualização gráfica
├── data/                             # Armazenamento persistente (SQLite / JSON)
│   ├── real_scenarios_para.json      # Cenários reais da cadeia do açaí no Pará
│   ├── experiments_verified_output.json # Saída auditada dos experimentos SymPy
│   └── history.db                    # Banco SQLite com histórico de simulações (se aplicável)
├── reproduce_experiments.py          # Script reprodutível de validação com SymPy
├── generate_report_and_slides.py     # Gerador automatizado de figuras, PDF e slides
├── requirements.txt                  # Dependências Python
├── LICENSE                           # Licença MIT
└── README.md                         # Documentação do projeto
```

### Estrutura da Persistência

Cada simulação salva armazena:
* **Identificação e auditoria:** `id`, `created_at`, `scenario_name`;
* **Parâmetros de entrada:** `D`, `K`, `c`, `h`, `theta`, `T_min`, `T_max`;
* **Solução e justificativa:** `T_opt`, `Q_opt`, `C_opt`, `cycle_spoilage_kg`, `spoilage_pct`, `first_derivative_residual`, `second_derivative`, `solution_type` (`interior` ou `boundary`), `elasticities_json`.

---

## 9. Limitações e Trabalhos Futuros

* **Limitações atuais:** demanda $D$ constante e determinística, taxa de deterioração $\theta$ fixa ao longo do ciclo e reposição instantânea (lead time nulo).
* **Trabalhos futuros:** inclusão de demanda estocástica sazonal (safra/entressafra), modelagem de $\theta(t)$ em função da temperatura real da câmara fria via sensores IoT e restrições de capacidade compartilhada entre múltiplos lotes.

---

## 10. Autores e Licença

Desenvolvido por **Hermes Tupinambá** e **Carlos Garcia** — Ciência da Computação, **CESUPA**.

Este projeto está licenciado sob a **Licença MIT** — consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
