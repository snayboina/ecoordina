# Release Notes - Versão v1.22: Alinhamento Dinâmico da Data Fim de Admissão com o Lote da Planilha

## 📝 Descrição das Alterações

1. **Ajuste Fino na Data Fim de Admissão**:
   - A função `getMaxAdmissionDate2026` foi atualizada para identificar a marca temporal da última atualização (`updatedAt`) enviada ao Supabase.
   - O sistema agora filtra apenas os colaboradores pertencentes ao lote mais recente da planilha enviada e obtém a maior data de admissão presente no lote (ex: `03/08/2026`), impedindo que dados antigos de uploads anteriores interfiram no filtro padrão.

2. **Parsing Rigoroso de Datas BR (`DD/MM/YYYY`)**:
   - Ajustada a função `parseFlexibleDate` para priorizar a ordem de formatos brasileiros (`DD/MM/YYYY`), prevenindo inversão de dia e mês durante o cálculo e exibição de dados.
   - Atualizados os componentes de interface (`FunctionsView`, `RoleSpreadsheetModal`, `CollaboratorModal`) para utilizar o mesmo parser flexível centralizado.

---

## 📊 Fluxo da Regra (Mermaid Diagram)

```mermaid
graph TD
    A["Subida de Planilha no Drive/Supabase"] --> B["Identifica Timestamp Máximo de updatedAt (Último Lote)"]
    B --> C["Filtra Colaboradores Atualizados na Janela do Último Lote"]
    C --> D["Calcula Maior Data de Admissão (ex: 03/08/2026)"]
    D --> E["Define endDate Padrão no Dashboard Admin"]
```

---

## 📂 Arquivos Modificados
- `admin-dashboard/src/App.tsx`
- `admin-dashboard/src/components/FunctionsView.tsx`
- `admin-dashboard/src/components/RoleSpreadsheetModal.tsx`
- `admin-dashboard/src/components/CollaboratorModal.tsx`
- `versao/v1.22-filtro-data-fim-admissao/App.tsx`
- `versao/v1.22-filtro-data-fim-admissao/CollaboratorModal.tsx`
- `versao/v1.22-filtro-data-fim-admissao/FunctionsView.tsx`
- `versao/v1.22-filtro-data-fim-admissao/RoleSpreadsheetModal.tsx`
- `versao/v1.22-filtro-data-fim-admissao/RELEASE_NOTES.md`
