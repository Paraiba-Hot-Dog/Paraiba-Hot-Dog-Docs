## RESUMO GERAL DO SEMESTRE

Ao longo do semestre, foram realizadas quatro sprints, totalizando 44 entregas entre funcionalidades, tarefas técnicas e correções. O trabalho abrangeu a organização do projeto, a evolução da infraestrutura e o aprimoramento dos fluxos de atendimento e gestão da plataforma Paraíba Hot Dog.

Na primeira etapa, foram migrados os repositórios para a organização do cliente, padronizados os processos de desenvolvimento e atualizados os serviços de hospedagem e autenticação, com adoção do Supabase e aquisição de domínio personalizado. Também foram entregues melhorias nas seções institucionais, na listagem de clientes e na homologação ponta a ponta da plataforma.

Nas sprints seguintes, o foco esteve na experiência de uso e nos recursos de gestão: melhorias no fluxo e na fila de pedidos, recuperação de senha, gestão de clientes e pontos de fidelidade, exportação de relatórios e implementação do painel de aquisição e conversão. O cardápio recebeu ajustes visuais e de responsividade, padronização de imagens e suporte a combos e grupos de complementos. Também foi desenvolvido um protótipo de integração com o iFood em ambiente de testes.

A etapa final concentrou-se em necessidades da operação, incluindo cadastro manual de clientes, identificação de pedidos para viagem, edição de observações dos itens e upload de imagens no Supabase Storage. Foram corrigidos problemas no cálculo e na finalização de pedidos, na alteração de pedidos já pagos, no resgate de pontos de fidelidade, no carregamento de permissões e nos horários apresentados nos relatórios. Essas entregas contribuíram para adequar a plataforma à rotina do restaurante.

A plataforma já está sendo utilizada pelo cliente em produção, com mais de 500 vendas realizadas em um dos restaurantes de sua rede. Seguimos acompanhando o uso da plataforma para que o cliente continue tendo uma experiência agradável, identificando necessidades e oportunidades de melhoria a partir da operação real.

## Sprints do semestre

Selecione uma sprint para visualizar as entregas.

<details class="sprint-card" markdown="1">
<summary>Sprint 1 - 02/09/2026 a 15/09/2026</summary>

O planejamento desta sprint está no [milestone Sprint 01](https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/milestone/1?closed=1).

### Entregas da Sprint

<table>
  <thead>
    <tr>
      <th>Desenvolvedores</th>
      <th align="right">Qtd. de HU/TT</th>
      <th>HU/TT</th>
      <th>Assunto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5"><a href="https://github.com/DanielFsR">Daniel Ferreira</a></td>
      <td rowspan="5" align="right">5</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/13">TT-13</a></td>
      <td>Migração de deploys para novos serviços</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/14">TT-14</a></td>
      <td>Compra de domínio personalizado</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/15">TT-15</a></td>
      <td>Padrão de branches e commits</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/16">TT-16</a></td>
      <td>Agendamento de requisição automática (cron job backend)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/17">TT-17</a></td>
      <td>Migração de autenticação do Keycloak para Supabase</td>
    </tr>
    <tr>
      <td rowspan="4"><a href="https://github.com/rafgpereira">Rafael Pereira</a></td>
      <td rowspan="4" align="right">4</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/2">TT-2</a></td>
      <td>Migração de repositórios para organização do cliente</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/3">TT-3</a></td>
      <td>Templates de issue</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/9">TT-9</a></td>
      <td>Template de Pull Request</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/10">TT-10</a></td>
      <td>Centralização de templates da organização</td>
    </tr>
    <tr>
      <td><a href="https://github.com/camilascareli">Camila Careli</a> / <a href="https://github.com/SamuelRicosta">Samuel Ribeiro</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/4">HU-4</a></td>
      <td>Edição da seção Sobre Nós</td>
    </tr>
    <tr>
      <td><a href="https://github.com/devMarcosVM">Marcos</a> / <a href="https://github.com/M4RINH0">Douglas Marinho</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/5">HU-5</a></td>
      <td>Edição da seção Dúvidas Frequentes</td>
    </tr>
    <tr>
      <td><a href="https://github.com/GustavoHaubert">Gustavo Haubert</a> / <a href="https://github.com/CA1RO">Cairo Florenço</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/6">HU-6</a></td>
      <td>Edição da seção Avaliações</td>
    </tr>
    <tr>
      <td><a href="https://github.com/PedroALuciano">Pedro Luciano</a> / <a href="https://github.com/caio-venancio">Caio Venâncio</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/7">HU-7</a></td>
      <td>Visualização e listagem de clientes</td>
    </tr>
    <tr>
      <td><a href="https://github.com/camilascareli">Camila Careli</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/11">HU-11</a></td>
      <td>Homologação ponta a ponta</td>
    </tr>
    <tr>
      <td>Todos</td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/12">TT-12</a></td>
      <td>Documentação da Sprint 01</td>
    </tr>
  </tbody>
</table>

### Resumo

- _Líder da Apresentação_: [Daniel Ferreira](https://github.com/DanielFsR)
- _Total de HU/TT concluídas:_ **15**
- _Início da Sprint:_ 02/09/2026
- _Fim da Sprint:_ 15/09/2026

![Resumo da Sprint 01](../img/milestone-sprint-01.png)

</details>

<details class="sprint-card" markdown="1">
<summary>Sprint 2 - 16/09/2026 a 07/10/2026</summary>

O planejamento desta sprint está no [milestone Sprint 02](https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/milestone/2?closed=1).

### Entregas da Sprint

<table>
  <thead>
    <tr>
      <th>Desenvolvedores</th>
      <th align="right">Qtd. de HU/TT</th>
      <th>HU/TT</th>
      <th>Assunto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/rafgpereira">Rafael Pereira</a> / <a href="https://github.com/DanielFsR">Daniel Ferreira</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/20">HU-20</a></td>
      <td>Melhorias no fluxo de pedido e fidelidade</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://github.com/camilascareli">Camila Careli</a> / <a href="https://github.com/SamuelRicosta">Samuel Ribeiro</a></td>
      <td rowspan="2" align="right">2</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/19">HU-19</a></td>
      <td>Recuperação de senha</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/23">HU-23</a></td>
      <td>Exploração de dados e exportação de relatórios no dashboard</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://github.com/devMarcosVM">Marcos</a> / <a href="https://github.com/M4RINH0">Douglas Marinho</a></td>
      <td rowspan="2" align="right">2</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/21">BUG-21</a></td>
      <td>Melhorias de feedback visual, busca e campos obrigatórios</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/22">BUG-22</a></td>
      <td>Correção do fluxo e navegação na fila de pedidos</td>
    </tr>
    <tr>
      <td><a href="https://github.com/GustavoHaubert">Gustavo Haubert</a> / <a href="https://github.com/CA1RO">Cairo Florenço</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/8">HU-8</a></td>
      <td>Gestão do cliente e ajuste de pontos (fidelidade)</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://github.com/PedroALuciano">Pedro Luciano</a> / <a href="https://github.com/caio-venancio">Caio Venâncio</a></td>
      <td rowspan="2" align="right">2</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/18">BUG-18</a></td>
      <td>Ajuste de responsividade do cardápio (visão do cliente) e Criação do ajuste de imagem e padronização da inclusão das mesmas.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/28">HU-28</a></td>
      <td>Protótipo de métricas de aquisição e conversão do site</td>
    </tr>
  </tbody>
</table>

### Resumo

- _Líder da Apresentação_: [Rafael Pereira](https://github.com/rafgpereira)
- _Total de HU/TT concluídas:_ **8**
- _Início da Sprint:_ 16/09/2026
- _Fim da Sprint:_ 08/10/2026

![Resumo da Sprint 02](../img/milestone-sprint-02.png)

</details>

<details class="sprint-card" markdown="1">
<summary>Sprint 3 - 08/10/2026 a 28/10/2026</summary>

O planejamento desta sprint está no [milestone Sprint 03](https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/milestone/3).

### Entregas da Sprint

<table>
  <thead>
    <tr>
      <th>Desenvolvedores</th>
      <th align="right">Qtd. de HU/TT</th>
      <th>HU/TT</th>
      <th>Assunto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/PedroALuciano">Pedro Luciano</a> / <a href="https://github.com/caio-venancio">Caio Venâncio</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/30">#30</a></td>
      <td>Implementar painel de aquisição e conversão</td>
    </tr>
    <tr>
      <td><a href="https://github.com/SamuelRicosta">Samuel Ribeiro</a> / <a href="https://github.com/camilascareli">Camila Careli</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/31">#31</a></td>
      <td>Melhorar o visual da aba de cardápio</td>
    </tr>
    <tr>
      <td><a href="https://github.com/caio-venancio">Caio Venâncio</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/33">#33</a></td>
      <td>robots.txt e sitemap.xml</td>
    </tr>
    <tr>
      <td><a href="https://github.com/M4RINH0">Douglas Marinho</a> / <a href="https://github.com/devMarcosVM">Marcos</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/34">#34</a></td>
      <td>Centralizar e sincronizar pedidos do iFood no portal — protótipo em ambiente de testes</td>
    </tr>
    <tr>
      <td><a href="https://github.com/GustavoHaubert">Gustavo Haubert</a> / <a href="https://github.com/CA1RO">Cairo Florenço</a></td>
      <td align="right">1</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/35">#35</a></td>
      <td>Visualizar justificativas de alterações nos pontos de fidelidade</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://github.com/rafgpereira">Rafael Pereira</a> / <a href="https://github.com/DanielFsR">Daniel Ferreira</a></td>
      <td rowspan="2" align="right">2</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/37">#37</a></td>
      <td>Melhorias de navegação: remoção de acesso restrito público e tela de configurações</td>
    </tr>
    <tr>
      <td>TT</td>
      <td>Ajuste de cron job para prevenção de inatividade do banco de dados e migração da conexão para IPv4 (Pooler)</td>
    </tr>
  </tbody>
</table>

### Resumo

- _Líder da Apresentação_: [Camila Careli](https://github.com/camilascareli)
- _Total de HU/TT concluídas:_ **7**
- _Início da Sprint:_ 08/10/2026
- _Fim da Sprint:_ 28/10/2026

</details>

<details class="sprint-card" markdown="1">
<summary>Sprint 4 - 02/11/2026 a 18/11/2026</summary>

O planejamento desta sprint está no [milestone Sprint 04](https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/milestone/4).

### Entregas da Sprint

Link para o video da [reunião de apresentação](https://drive.google.com/file/d/1V0i8pZysx1OdmePFKSBEFpCDtMwFiViI/view?t=4.38) com o cliente.

<table>
  <thead>
    <tr>
      <th>Desenvolvedores</th>
      <th align="right">Qtd. de HU/TT</th>
      <th>HU/TT</th>
      <th>Assunto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3"><a href="https://github.com/PedroALuciano">Pedro Luciano</a> / <a href="https://github.com/caio-venancio">Caio Venâncio</a></td>
      <td rowspan="3" align="right">3</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/38">#38</a></td>
      <td>Montar combos e grupos de complementos no cardápio</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/40">#40</a></td>
      <td>Ordem das categorias do cardápio instável</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/43">#43</a></td>
      <td>Cadastrar cliente manualmente no painel</td>
    </tr>
    <tr>
      <td rowspan="3"><a href="https://github.com/SamuelRicosta">Samuel Ribeiro</a> / <a href="https://github.com/camilascareli">Camila Careli</a></td>
      <td rowspan="3" align="right">3</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/41">#41</a></td>
      <td>Upload de imagens no Supabase Storage</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/42">#42</a></td>
      <td>Painel lento ao carregar permissões, sem feedback de loading</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/44">#44</a></td>
      <td>Mock de autenticação para ambiente local</td>
    </tr>
    <tr>
      <td rowspan="3"><a href="https://github.com/M4RINH0">Douglas Marinho</a> / <a href="https://github.com/devMarcosVM">Marcos</a></td>
      <td rowspan="3" align="right">3</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/45">#45</a></td>
      <td>Marcar pedido "para viagem"</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/50">#50</a></td>
      <td>Editar a observação de um item já anotado</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/51">#51</a></td>
      <td>Finalizar pedido é lento e falha no PostgreSQL</td>
    </tr>
    <tr>
      <td rowspan="3"><a href="https://github.com/GustavoHaubert">Gustavo Haubert</a> / <a href="https://github.com/CA1RO">Cairo Florenço</a></td>
      <td rowspan="3" align="right">3</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/47">#47</a></td>
      <td>Pedido pago podia ser reaberto e alterado</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/48">#48</a></td>
      <td>Resgate de fidelidade com pontos errados e desconto não exibido</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/49">#49</a></td>
      <td>BI e relatórios usam horário UTC em vez de Brasília</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://github.com/rafgpereira">Rafael Pereira</a> / <a href="https://github.com/DanielFsR">Daniel Ferreira</a></td>
      <td rowspan="2" align="right">2</td>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/39">#39</a></td>
      <td>Unidades com dados fixos e desatualizados</td>
    </tr>
    <tr>
      <td><a href="https://github.com/Paraiba-Hot-Dog/Paraiba-Hot-Dog-Docs/issues/46">#46</a></td>
      <td>Total do pedido incorreto (itens duplicados e acréscimo de combo)</td>
    </tr>
  </tbody>
</table>

### Resumo

- _Líder da Apresentação_: [Cairo Florenço](https://github.com/CA1RO)
- _Total de HU/TT concluídas:_ **14**
- _Início da Sprint:_ 02/11/2026
- _Fim da Sprint:_ 18/11/2026

---

</details>
