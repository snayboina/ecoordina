# Release Notes - Versão v1.21: Filtro de Datas e Status de Liberação E-COORDINA

## 📝 Descrição das Alterações

1. **Reestruturação das Regras de Status & Liberação**:
   - O indicador de **LIBERADO** agora é determinado exclusivamente pela presença da `DATA DE LIBERAÇÃO E-COORDINA` (`liberationDate` / `liberacao_ecoordin`).
   - O indicador de **PENDENTE** agora é determinado por registros que possuem `DATA ADMISSÃO`, porém a `DATA DE LIBERAÇÃO E-COORDINA` está vazia/ausente.

2. **Período de Datas na Visão Geral (Dashboard Admin)**:
   - Adicionado o seletor de período de datas (`Início` | `Fim`) no topo do Dashboard (`Visão Geral`).
   - O rótulo da página exibe dinamicamente o intervalo selecionado (ex: `01/06/2026 à 06/08/2026`).

3. **Sincronização com Mobile App**:
   - A função `isReleased` no App Mobile foi alinhada com a mesma regra do Dashboard.

---

## 📊 Fluxo da Regra (Mermaid Diagram)

```mermaid
graph TD
    A["Entrada do Registro (Supabase / Planilha)"] --> B{"Possui Data Admissão no Período?"}
    B -- Não --> C["Ignorado pelo Filtro de Período"]
    B -- Sim --> D{"Data de Liberação E-COORDINA está preenchida?"}
    D -- Sim --> E["Status: LIBERADO (Contagem de Liberados)"]
    D -- Não --> F["Status: PENDENTE (Contagem de Pendentes)"]
```

---

## 📂 Arquivos Modificados
- `admin-dashboard/src/App.tsx`
- `admin-dashboard/src/services/api.ts`
- `admin-dashboard/src/components/FunctionsView.tsx`
- `admin-dashboard/src/components/RoleSpreadsheetModal.tsx`
- `mobile-app/src/App.tsx`
- `.agent/AGENTS.md`
