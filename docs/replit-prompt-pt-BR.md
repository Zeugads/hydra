# Prompt para criar no Replit: App de Calendário Anual de Plantões

Use este prompt no Replit AI (ou no agente de código) para gerar o app completo:

---

Crie um aplicativo web completo, em **português do Brasil**, para gestão de **calendário anual de plantões**.

## Objetivo do app
Quero visualizar o ano inteiro em calendário e planejar minha rotina de trabalho e folgas.

## Perfil do usuário
No app, inclua campos para:
- Nome
- Profissão
- Posto de trabalho
- Equipe

Esses dados devem ficar salvos localmente (localStorage) e também preparados para persistência em banco no futuro.

## Requisitos principais

### 1) Calendário anual completo
- Exibir os 12 meses do ano na mesma tela (visão anual).
- Permitir trocar de ano (anterior/próximo).
- Destaque visual para:
  - Dia atual
  - Finais de semana
  - Feriados nacionais do Brasil
  - Dias de plantão
  - Folgas
  - Férias convencionais
  - Férias-prêmio

### 2) Configuração de escala de plantão
Permitir ao usuário escolher o tipo de escala:
1. **24h de trabalho por 72h de descanso**
2. **12h de trabalho por 36h de descanso**
3. **Diarista 4x3** (4 dias de trabalho por 3 dias de descanso)

Para cada escala:
- Permitir escolher **data de início** da escala.
- Gerar automaticamente a sequência ao longo do ano.
- Permitir edição manual de dias específicos (ex.: transformar plantão em folga).

Para a escala **Diarista 4x3**:
- Permitir personalizar o padrão dos 4 dias de trabalho e 3 de descanso (ex.: horários/turnos ou variação entre dias), com uma interface simples.

### 3) Marcação manual de folgas
- Permitir marcar dias como:
  - “Quero folgar” (planejado)
  - “Folguei” (realizado)
- Mostrar esses status no calendário com cores/legendas diferentes.

### 4) Férias convencionais (dias úteis)
Implementar regra de férias convencionais com **máximo de 25 dias úteis** por ciclo:
- Opções válidas:
  - 25 dias úteis (bloco único)
  - 15 dias úteis + 10 dias úteis (dois blocos)
- O usuário escolhe as datas de início dos blocos.
- O sistema deve calcular automaticamente os períodos considerando **apenas dias úteis**.
- **Não contar** sábados, domingos e feriados nacionais como dia útil.
- Exibir automaticamente a **data de retorno ao trabalho**.
- Bloquear combinações inválidas e mostrar mensagem explicativa.

### 5) Férias-prêmio (dias corridos)
Implementar férias-prêmio com contagem em **dias corridos** (inclui finais de semana e feriados):
- Opções válidas:
  - 20 + 10 dias corridos
  - 15 + 15 dias corridos
  - 30 dias corridos (bloco único)
- O usuário escolhe as datas de início.
- O sistema calcula fim de cada bloco e **data de retorno ao trabalho** automaticamente.
- Validar para impedir combinações fora das regras.

### 6) Motor de regras e conflitos
Criar um mecanismo de validação para conflitos de agenda:
- Detectar sobreposição entre plantão e férias/folgas.
- Alertar quando houver conflito e sugerir ajuste.
- Prioridade de marcação (sugestão): férias > folga > plantão automático.
- Permitir confirmação manual do usuário em caso de exceção.

### 7) Relatórios e indicadores
Mostrar painel com:
- Total de plantões no mês/ano
- Total de folgas
- Dias de férias convencionais usados/restantes
- Dias de férias-prêmio usados/restantes
- Próxima data de retorno ao trabalho (considerando afastamentos lançados)

### 8) UX/UI
- Interface limpa, responsiva e moderna.
- Legenda de cores clara.
- Modal/side panel para editar um dia.
- Botões de ação rápida:
  - “Aplicar escala automática”
  - “Marcar férias convencionais”
  - “Marcar férias-prêmio”
  - “Exportar agenda”

### 9) Exportação e armazenamento
- Salvar dados no localStorage.
- Exportar agenda em JSON e CSV.
- Preparar estrutura para futura sincronização em nuvem.

## Stack sugerida
Use:
- Front-end: React + TypeScript + Vite
- UI: TailwindCSS
- Datas: date-fns
- Estado: Zustand (ou Context API)

## Entregáveis esperados
1. Projeto funcional executando no Replit.
2. Código organizado por módulos:
   - components/
   - services/
   - hooks/
   - utils/
   - types/
3. Funções de cálculo de escala e férias separadas e testáveis.
4. Testes unitários para regras de:
   - dias úteis
   - dias corridos
   - retorno ao trabalho
   - conflitos
5. README em português com instruções de uso.

## Critérios de aceitação
- Consigo ver o ano inteiro.
- Consigo configurar qualquer uma das 3 escalas.
- Consigo marcar folgas e férias conforme regras.
- O sistema calcula corretamente períodos e retorno.
- O sistema valida limites e conflitos.
- A interface é simples de usar no desktop e celular.

Ao final, gere também:
- um resumo das funcionalidades implementadas;
- uma lista de melhorias futuras;
- instruções para publicar o app.

---

Se quiser, eu posso gerar também uma **versão alternativa desse prompt mais curta**, ideal para colar direto no Replit em uma única mensagem.
