## Estrutura de Dados

A aplicação organiza os dados em memória através de **dicionários indexados por identificador único** (`dict[str, dict]`) dentro de classes gestoras (`VesselManager`, `BerthManager` e `StayManager`)[cite: 3, 4, 5, 10], com persistência em ficheiro **JSON** (`marina_data.json`), exportação **CSV**, cópias de segurança datadas e registo de auditoria em **LOG**[cite: 6, 7, 8, 10].

---

### 1. Entidades Principais (em Memória)

#### Embarcações (`VesselManager` — `vessels.py`)
Dicionário `vessels: Dict[str, dict]` onde a chave é a matrícula/registo em maiúsculas (`reg_num`, ex.: `"PT-1001-L"`)[cite: 5, 10].

| Campo | Tipo | Descrição / Exemplo |
| :--- | :--- | :--- |
| `reg_num` | `str` | Identificador único / matrícula em maiúsculas (ex.: `"PT-1001-L"`)[cite: 5, 10] |
| `name` | `str` | Nome da embarcação (ex.: `"Santa Maria"`)[cite: 5, 10] |
| `type` | `str` | Tipo ou classe (ex.: `"Veleiro"`, `"Lancha Rápida"`)[cite: 5, 10] |
| `length` | `float` | Comprimento em metros (`> 0`)[cite: 5, 10] |
| `draft` | `float` | Calado em metros (`> 0`)[cite: 5, 10] |
| `owner` | `str` | Nome do proprietário (ex.: `"Manuel Silva"`)[cite: 5, 10] |
| `contact` | `str` | Contacto telefónico (ex.: `"910000001"`)[cite: 5, 10] |

#### Postos de Amarração / Vagas (`BerthManager` — `berths.py`)
Dicionário `berths: Dict[str, dict]` indexado pelo ID do posto em maiúsculas (`berth_id`, ex.: `"A-01"`, `"B-02"`)[cite: 3, 10].

| Campo | Tipo | Descrição / Valores |
| :--- | :--- | :--- |
| `berth_id` | `str` | Identificador do posto/vaga (ex.: `"A-01"`)[cite: 3, 10] |
| `max_length` | `float` | Comprimento máximo suportado em metros (`> 0`)[cite: 3, 10] |
| `max_draft` | `float` | Calado máximo suportado em metros (`> 0`)[cite: 3, 10] |
| `has_water` | `bool` | Disponibilidade de ligação de água[cite: 3, 10] |
| `has_electricity` | `bool` | Disponibilidade de ligação elétrica[cite: 3, 10] |
| `status` | `str` | Estado atual: `"LIVRE"`, `"OCUPADA"` ou `"MANUTENCAO"`[cite: 3, 10] |
| `current_vessel` | `str \| None` | Matrícula da embarcação atracada ou `None` quando livre[cite: 3, 10] |

#### Estadias (`StayManager` — `stays.py`)
Dicionário `stays: Dict[str, dict]` indexado por ID sequencial formatado (`stay_id`, ex.: `"STAY-0001"`)[cite: 4].

| Campo | Tipo | Descrição / Valores |
| :--- | :--- | :--- |
| `stay_id` | `str` | Identificador sequencial (formato `STAY-XXXX`)[cite: 4] |
| `vessel_reg` | `str` | Referência à matrícula da embarcação (`reg_num`)[cite: 4, 5] |
| `berth_id` | `str` | Referência ao posto de amarração atribuído (`berth_id`)[cite: 3, 4] |
| `check_in_date` | `str` | Data e hora de entrada (`"%Y-%m-%d %H:%M"`)[cite: 4] |
| `planned_days` | `int` | Número de dias previstos de permanência (`> 0`)[cite: 4] |
| `use_water` | `bool` | Indica se utiliza serviço de água (`3.00€`/dia)[cite: 4] |
| `use_power` | `bool` | Indica se utiliza serviço de energia (`5.00€`/dia)[cite: 4] |
| `status` | `str` | Estado da estadia: `"ATIVA"` ou `"CONCLUIDA"`[cite: 4] |
| `check_out_date` | `str \| None` | Data e hora de saída (`"%Y-%m-%d %H:%M"`) ou `None` enquanto ativa[cite: 4] |
| `total_cost` | `float` | Valor total calculado no check-out (arredondado a 2 casas decimais)[cite: 4] |

---

### 2. Relações e Cálculo Tarifário

* **Ligação entre entidades:** Cada estadia (`Stay`) associa uma embarcação (`vessel_reg`) a um posto (`berth_id`)[cite: 4]. O posto mantém em `current_vessel` a embarcação atualmente atracada[cite: 3, 10].
* **Alocação de vagas:** `find_suitable_berth(length, draft)` ordena as vagas livres por `max_length` crescente e devolve a primeira que cumpra `max_length >= length` e `max_draft >= draft`[cite: 3].
* **Faturação no check-out:** O custo base diário é de `2.50€` por metro de comprimento da embarcação (`DAILY_RATE_PER_METER`)[cite: 4]. A este valor acrescem `3.00€`/dia (`WATER_FEE_PER_DAY`) se `use_water` for verdadeiro e `5.00€`/dia (`POWER_FEE_PER_DAY`) se `use_power` for verdadeiro[cite: 4].

---

### 3. Persistência, Backups, Relatórios e Logs

* **Base de dados (`marina_data.json`):** Carregada no arranque e gravada pelo `main.py` através de `load_database()` e `save_database(...)`[cite: 10].
* **Backups (`backups.py`):** A função `criar_backup()` copia `marina_data.json` para a pasta `backups/` com sufixo de data/hora (`marina_backup_AAAAMMDD_HHMMSS.json`)[cite: 6].
* **Relatórios e exportação (`f_reports.py`):** `ReportManager` recebe listas de embarcações, postos e estadias para calcular métricas de ocupação, identificar estadias em atraso e exportar estadias para `relatorio_estadias.csv`[cite: 7].
* **Auditoria (`logs.py`):** `configurar_logger()` cria um logger (`MarinaAudit`) que escreve eventos com data/hora, nível e mensagem em `marina_audit.log` (`UTF-8`)[cite: 8].

---

> **Nota técnica detetada no código (boa para revisão interna / documentação de melhorias):**
> * Em `berths.py`, o método `update_berth_maintenance` aparece definido duas vezes seguidas[cite: 3]. No `main.py` é chamada `bm.set_berth_occupancy(...)`[cite: 10], que não consta na versão de `berths.py` enviada[cite: 3] — convém verificar se esse método está noutro ramo ou ficheiro[cite: 2].
> * Em `f_reports.py`, alguns campos e estados esperados (`"ocupado"`, `"manutencao"`, `"ativa"`, `"data_saida_prevista"`) diferem ligeiramente dos usados em `berths.py` e `stays.py` (`"OCUPADA"`, `"MANUTENCAO"`, `"ATIVA"`, `"planned_days"`)[cite: 3, 4, 7], o que vale a pena alinhar[cite: 3, 4, 7].