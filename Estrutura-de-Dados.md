## Estrutura de Dados

A aplicação organiza os dados em memória através de **dicionários indexados por identificador único** (`dict[str, dict]`) dentro das classes gestoras (`VesselManager`, `BerthManager` e `StayManager`)[cite: 11, 12, 13, 20]. A solução inclui persistência em ficheiro **JSON** (`marina_data.json` via `storage`), cópias de segurança datadas (`backups_2.py`), relatórios/exportação (`f_reports_2.py` e `reports`), registo de auditoria (`logs_2.py`) e documentação operacional (`MANUAL_CLI.md`)[cite: 14, 15, 16, 17, 18, 20].

---

### 1. Entidades Principais (em Memória)

#### Embarcações (`VesselManager` — `vessels_2.py`)
Dicionário `vessels: Dict[str, dict]` onde a chave é a matrícula/registo em maiúsculas (`reg_num`, ex.: `"PT-1001-L"`)[cite: 13, 20].

| Campo | Tipo | Descrição / Exemplo |
| :--- | :--- | :--- |
| `reg_num` | `str` | Identificador único / matrícula em maiúsculas (ex.: `"PT-1001-L"`)[cite: 13, 20] |
| `name` | `str` | Nome da embarcação (ex.: `"Santa Maria"`)[cite: 13, 20] |
| `type` | `str` | Tipo ou classe (ex.: `"Veleiro"`, `"Lancha Rápida"`)[cite: 13, 20] |
| `length` | `float` | Comprimento em metros (`> 0`)[cite: 13, 20] |
| `draft` | `float` | Calado em metros (`> 0`)[cite: 13, 20] |
| `owner` | `str` | Nome do proprietário (ex.: `"Manuel Silva"`)[cite: 13, 20] |
| `contact` | `str` | Contacto telefónico (ex.: `"910000001"`)[cite: 13, 20] |

#### Postos de Amarração / Vagas (`BerthManager` — `berths_2.py`)
Dicionário `berths: Dict[str, dict]` indexado pelo ID do posto em maiúsculas (`berth_id`, ex.: `"A-01"`, `"B-02"`)[cite: 11, 20].

| Campo | Tipo | Descrição / Valores |
| :--- | :--- | :--- |
| `berth_id` | `str` | Identificador do posto/vaga (ex.: `"A-01"`)[cite: 11, 20] |
| `max_length` | `float` | Comprimento máximo suportado em metros (`> 0`)[cite: 11, 20] |
| `max_draft` | `float` | Calado máximo suportado em metros (`> 0`)[cite: 11, 20] |
| `has_water` | `bool` | Disponibilidade de ligação de água[cite: 11, 20] |
| `has_electricity` | `bool` | Disponibilidade de ligação elétrica[cite: 11, 20] |
| `status` | `str` | Estado atual: `"LIVRE"`, `"OCUPADA"` ou `"MANUTENCAO"`[cite: 11, 20] |
| `current_vessel` | `str \| None` | Matrícula da embarcação atracada ou `None` quando livre[cite: 11, 20] |

#### Estadias (`StayManager` — `stays_2.py`)
Dicionário `stays: Dict[str, dict]` indexado por ID sequencial formatado (`stay_id`, ex.: `"STAY-0001"`)[cite: 12].

| Campo | Tipo | Descrição / Valores |
| :--- | :--- | :--- |
| `stay_id` | `str` | Identificador sequencial (formato `STAY-XXXX`)[cite: 12] |
| `vessel_reg` | `str` | Referência à matrícula da embarcação (`reg_num`)[cite: 12, 13] |
| `berth_id` | `str` | Referência ao posto de amarração atribuído (`berth_id`)[cite: 11, 12] |
| `check_in_date` | `str` | Data e hora de entrada (`"%Y-%m-%d %H:%M"`)[cite: 12] |
| `planned_days` | `int` | Número de dias previstos de permanência (`> 0`)[cite: 12] |
| `use_water` | `bool` | Indica se utiliza serviço de água (`3.00€`/dia)[cite: 12] |
| `use_power` | `bool` | Indica se utiliza serviço de energia (`5.00€`/dia)[cite: 12] |
| `status` | `str` | Estado da estadia: `"ATIVA"` ou `"CONCLUIDA"`[cite: 12] |
| `check_out_date` | `str \| None` | Data e hora de saída (`"%Y-%m-%d %H:%M"`) ou `None` enquanto ativa[cite: 12] |
| `total_cost` | `float` | Valor total calculado no check-out (arredondado a 2 casas decimais)[cite: 12] |

---

### 2. Relações, Alocação e Cálculo Tarifário

* **Ligação entre entidades:** Cada estadia (`Stay`) associa uma embarcação (`vessel_reg`) a um posto (`berth_id`)[cite: 12]. O posto mantém em `current_vessel` a embarcação atualmente atracada[cite: 11, 20].
* **Alocação de vagas:** `find_suitable_berth(length, draft)` ordena as vagas livres por `max_length` crescente e devolve a primeira que cumpra `max_length >= length` e `max_draft >= draft`[cite: 11].
* **Faturação no check-out:** O custo base diário é de `2.50€` por metro de comprimento da embarcação (`DAILY_RATE_PER_METER`)[cite: 12]. A este valor acrescem `3.00€`/dia (`WATER_FEE_PER_DAY`) se `use_water` for verdadeiro e `5.00€`/dia (`POWER_FEE_PER_DAY`) se `use_power` for verdadeiro[cite: 12].

---

### 3. Persistência, Backups, Relatórios, Logs e Testes

* **Base de dados (`main_2.py` / `storage`):** Carregada no arranque (`load_database()`) e gravada em disco (`save_database(vn.vessels, bm.berths, sm.stays)`), inclusive no encerramento limpo ou interrupção por `KeyboardInterrupt`[cite: 20].
* **Backups (`backups_2.py`):** A função `criar_backup()` copia `marina_data.json` para `backups/` com sufixo de data/hora (`marina_backup_AAAAMMDD_HHMMSS.json`)[cite: 15].
* **Relatórios e exportação (`f_reports_2.py` e `reports`):**
  * `ReportManager` (`f_reports_2.py`) recebe listas de `vessels`, `berths` e `stays` para calcular resumo de ocupação, listar estadias em atraso e exportar estadias para `relatorio_estadias.csv`[cite: 16].
  * O `main_2.py` e o `test_reports.py` invocam funções do módulo `reports` (`gerar_relatorio_ocupacao`, `gerar_relatorio_financeiro` e `gerar_relatorio_alertas`) sobre os dicionários `bm.berths` e `sm.stays`[cite: 18, 20].
* **Auditoria (`logs_2.py`):** `configurar_logger()` configura o logger `MarinaAudit` com escrita em `marina_audit.log` (`UTF-8`) no formato `"%(asctime)s | %(levelname)s | %(message)s"`[cite: 17].
* **Testes e operação (`test_reports.py`, `testes_2.py`, `MANUAL_CLI.md`):** Cobrem cálculos de relatórios/alertas[cite: 18], regras de tarifa e validação de comprimento[cite: 19], e o fluxo da aplicação CLI[cite: 14].

---
