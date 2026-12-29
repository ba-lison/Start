# SDD-[NNN] — Desenho técnico (Software Design Document) — [TÍTULO]

> propósito: traduzir o `PRD-[NNN]` em requisitos, componentes, contratos, dados e verificação. É dos agentes: a pessoa não aprova
> ler quando: planejamento e execução das Tasks da Build
> atualizar quando: Fase 03 ou revisão arquitetural (`DEC-xxx` / `ADR`)
> status: [DRAFT | APPROVED, depois da conferência de outro agente]
> cobre_prd: `.memory/prd/PRD-[NNN].md`

## 1. Requisitos e Critérios (vindos do PRD)
- **RF-001** (PRD, item [n]): [requisito testável]
  - `CA-01` [dado X, quando Y, então Z]
  - `CA-02` [erro ou limite e o que deve continuar funcionando]
- **RNF-001** (PRD, [seção]): [desempenho, segurança, privacidade ou compatibilidade real]

## 2. Visão de Componentes e Fronteiras
- [módulos/camadas, responsabilidades claras, sem over-engineering]

## 3. Contratos, Interfaces e Modelo de Dados
- **APIs / CLIs / Eventos:** [assinaturas principais]
- **Banco / Arquivos / Schema:** [tabelas, formatos e migração se houver]

## 4. Decisões Técnicas e Riscos
- **Decisões vinculadas:** `[DEC-xxx / ADR-NNNN]`
- **Riscos técnicos e mitigação:** [curto e prático]

## 5. Estratégia de Testes e Verificação
- `[RF ou RNF / CA]` → [componente ou contrato] → [teste antes do código ou prova direta, motivo e onde verificar]

## 6. Conferência por Outro Agente
- **[1 | 2] de 2:** [APROVADO | REPROVADO: o que reprovou e o conserto] · Anotações: [nenhuma | lista]
