# 📄 Relatório 2 – FinanAI Control
### 1. Objetivo do Projeto  
Desenvolver um sistema web para **controle financeiro pessoal**, onde a IA ajuda a organizar automaticamente as despesas, categorizando e gerando relatórios inteligentes.  

### 2. Público-Alvo  
- Pessoas que querem substituir planilhas manuais.  
- Usuários que desejam praticidade e insights sobre gastos.  

### 3. Funcionalidades  
#### **MVP (versão inicial):**  
- Cadastro manual de gastos (valor, descrição, categoria, data).  
- Listagem dos gastos por mês.  
- Cálculo automático do total gasto no período.  

#### **Versão Avançada:**  
- Inserção rápida de gastos por texto livre (ex: “Uber R$ 20 ontem”).  
- IA categoriza automaticamente (transporte, alimentação, lazer, etc.).  
- Relatórios inteligentes → comparações entre meses, alertas de aumento de gastos.  
- Gráficos interativos de pizza/linha com histórico de gastos.  
- Definição de metas financeiras (ex: gastar no máximo R$500 com lazer).  
- Alertas automáticos → “Você já gastou 80% da meta de alimentação este mês”.  
- Exportação de relatórios em PDF.  

### 4. Diferencial  
A **IA atua como secretária financeira**, interpretando descrições de gastos, categorizando e gerando insights úteis. O usuário não precisa se preocupar em organizar manualmente.  

### 5. Tecnologias  
- **Frontend:** React + TypeScript + Tailwind CSS.  
- **Backend:** Node.js + Express.  
- **Banco de Dados:** PostgreSQL (ou SQLite no MVP).  
- **IA:** OpenAI API inicialmente, com possibilidade de Ollama local futuramente.  
- **Extras:**  
  - Chart.js/Recharts para visualização gráfica.  
  - JWT para autenticação.  
  - Docker para containerização.  

### 6. Futuras Evoluções  
- Integração com bancos digitais (importação automática de extratos).  
- Projeções financeiras com IA (planejamento de médio e longo prazo).  
- Sugestões personalizadas de economia.  
