# SDD — Especificação Orientada por Desenvolvimento
## Plataforma Digital de Interesses, Descobertas e Organização Pessoal

**Documento:** SDD.md  
**Versão:** 0.3 — requisitos e decisões funcionais consolidados  
**Status:** Especificação funcional em consolidação; decisões da primeira rodada registradas, detalhamento técnico ainda pendente  
**Metodologia:** Spec-Driven Development (SDD)  
**Data:** 04/12/2026

---

## 1. Finalidade deste documento

Este documento inicia a especificação do projeto por meio de uma descrição organizada da visão do produto, dos módulos previstos, das decisões já tomadas e dos pontos que ainda precisam ser investigados.

Ele deverá servir como referência para transformar a concepção inicial em requisitos verificáveis, regras de negócio, casos de uso, fluxos, critérios de aceitação e restrições.

**Este documento não é uma autorização para iniciar a implementação.** Não deve ser interpretado como uma especificação completa, arquitetura definitiva ou lista fechada de funcionalidades. Tudo o que estiver identificado como pendente, hipótese ou possibilidade deverá ser discutido antes de ser tratado como requisito aprovado.

O processo deverá priorizar clareza, segurança, simplicidade necessária e ausência de funcionalidades ou dependências sem justificativa.

## 2. Visão geral do produto

A proposta é desenvolver uma plataforma digital multifuncional e personalizável que reúna, em um único ambiente, interesses pessoais, referências, produtos, conteúdos, serviços e ferramentas.

A plataforma deverá combinar características de um espaço pessoal, um ambiente de descoberta, um catálogo organizado e uma experiência social complementar. Não deverá ser reduzida a uma loja virtual, rede social, catálogo de produtos ou organizador convencional.

Cada usuário deverá poder construir um ambiente próprio, de acordo com seus interesses e preferências, salvando referências, organizando coleções, descobrindo novos conteúdos e acessando serviços externos.

A plataforma deverá nascer com uma estrutura modular e expansível, permitindo adicionar novas categorias e áreas sem limitar o produto às primeiras ideias apresentadas.

### 2.1. Objetivo geral

Oferecer um ambiente centralizado no qual usuários possam organizar interesses pessoais, descobrir produtos e conteúdos, acessar serviços externos, receber recomendações e, quando desejarem, compartilhar partes de seu universo digital.

### 2.2. Princípios do produto

1. **Personalização:** permitir que cada usuário adapte seu ambiente.
2. **Modularidade:** manter áreas com responsabilidades claras.
3. **Expansibilidade:** permitir novas categorias e módulos.
4. **Integração:** conectar informações e serviços externos quando permitido.
5. **Organização:** permitir salvar, classificar, localizar e recuperar conteúdos.
6. **Descoberta:** facilitar a descoberta de novos interesses.
7. **Privacidade:** oferecer controle sobre dados e compartilhamentos.
8. **Confiabilidade:** identificar a origem de conteúdos e fontes externas.
9. **Independência:** permitir o uso das áreas pessoais sem participação social.
10. **Simplicidade técnica:** evitar dependências, serviços e funcionalidades desnecessários.
11. **Segurança prioritária:** considerar segurança desde a concepção, não como etapa posterior.

## 3. Público e atores inicialmente identificados

Os atores abaixo são preliminares. Suas permissões exatas deverão ser especificadas em uma etapa própria.

| Ator | Descrição inicial |
|---|---|
| Visitante | Pessoa sem sessão autenticada, com acesso limitado às áreas públicas que forem definidas. |
| Usuário autenticado | Pessoa que utiliza os recursos pessoais, configurações, coleções e demais módulos disponíveis. |
| Administrador | Responsável pela administração da plataforma, seus módulos, conteúdos, integrações e configurações globais. |

Não estão definidos, neste momento, níveis adicionais de administração, moderação ou suporte.

## 4. Estrutura funcional e módulos

### 4.1. Página inicial e ambiente pessoal

A página inicial deverá priorizar o ambiente pessoal do usuário, e não uma vitrine genérica de produtos.

A composição exata da página inicial, seus componentes, atalhos e possibilidades de personalização ainda deverá ser especificada.

### 4.2. Personal Life

Área central para organizar interesses e referências pessoais.

#### 4.2.1. My Closet — guarda-roupa virtual

Deverá permitir organizar roupas, calçados, acessórios e referências de moda.

Funcionalidades previstas para especificação:
- Salvar itens encontrados na internet.
- Cadastrar manualmente itens.
- Adicionar imagens e referências.
- Pesquisar itens na própria plataforma.
- Organizar itens por categorias, marcas e outras classificações.
- Diferenciar itens que o usuário possui daqueles que deseja adquirir.
- Criar listas de desejos.
- Montar outfits manualmente.
- Receber sugestões de combinações por IA.
- Encontrar produtos semelhantes e acessar lojas externas.

O módulo deverá considerar tanto peças que o usuário já possui quanto produtos encontrados externamente. As regras detalhadas de organização e montagem de outfits ainda serão definidas.

#### 4.2.2. My Music — biblioteca musical

Deverá permitir organizar artistas, músicas, álbuns e referências musicais.

Direcionamentos confirmados:
- Integração mais profunda possível com o Spotify, por meio de APIs quando disponíveis e permitidas.
- Organização de artistas, músicas e álbuns.
- Possibilidade de salvar e agrupar referências musicais.
- Redirecionamento para o conteúdo correspondente no Spotify.
- Recomendações musicais relacionadas aos interesses do usuário.

A disponibilidade de cada recurso dependerá das APIs, permissões, políticas, limites e condições vigentes do Spotify. Não se deve presumir que todos os dados ou ações estarão disponíveis.

#### 4.2.3. My Room — ambiente pessoal

Área destinada a referências de decoração, móveis, objetos pessoais e setups.

Possibilidades iniciais:
- Salvar móveis e objetos.
- Organizar referências de quartos e ambientes.
- Salvar produtos relacionados a setups.
- Criar coleções de decoração.
- Encontrar produtos e lojas relacionados às referências.

#### 4.2.4. Outras categorias pessoais

A plataforma não deverá ficar limitada a moda, música e decoração. Poderão ser estudadas categorias como tecnologia, fotografia, automóveis, viagens, esportes, cinema, arte e outros interesses.

A inclusão de novas categorias deverá respeitar a estrutura modular e não deverá ser considerada aprovada automaticamente apenas por estar listada neste documento.

### 4.3. Explore — descoberta

Área destinada à descoberta de produtos, conteúdos, marcas, serviços e interesses.

Direcionamento definido: modelo híbrido, combinando:
- Catálogo próprio, organizado e administrado pela plataforma.
- Informações e referências provenientes de fontes externas, APIs e links.
- Recomendações personalizadas por IA.
- Pesquisa iniciada pelo usuário.
- Curadoria de procedência e confiabilidade.
- Redirecionamento para os sites ou serviços responsáveis.

A plataforma não deverá ser tratada como uma loja própria por padrão. Sua função inicial será organizar, apresentar e conectar referências a serviços externos.

A forma de pesquisa, atualização de informações, critérios de inclusão no catálogo e processo de verificação de fontes ainda deverá ser detalhada.

### 4.4. Collections — coleções personalizadas

Área para criação e organização de coleções próprias.

Uma coleção poderá reunir diferentes tipos de conteúdo, como produtos, músicas, imagens e referências, sem precisar pertencer a uma única categoria.

Exemplos ilustrativos:
- My Streetwear
- Dream Setup
- Favorite Albums
- Future Bedroom
- Sneakers Wishlist

As regras de visibilidade, compartilhamento, ordenação e colaboração ainda deverão ser especificadas.

### 4.5. Education — área estudantil

Módulo opcional, inicialmente desativado por padrão e ativável pelo usuário nas configurações.

Objetivo: ajudar estudantes e pessoas interessadas em aprendizagem a encontrar e organizar recursos educacionais.

Possibilidades iniciais:
- Diretório de fontes confiáveis para pesquisas.
- Bibliotecas digitais.
- Artigos científicos e materiais acadêmicos.
- Cursos gratuitos e pagos.
- Plataformas educacionais.
- Organização de materiais e links de estudo.
- Pesquisa de instituições e conteúdos por área do conhecimento.

A plataforma deverá identificar a origem das fontes e diferenciar materiais acadêmicos, conteúdos didáticos, cursos e fontes de consulta.

### 4.6. Business — área empresarial e profissional

Módulo opcional, inicialmente desativado por padrão e ativável pelo usuário nas configurações.

Objetivo: organizar e facilitar a descoberta de ferramentas, recursos e conteúdos relacionados a negócios e desenvolvimento profissional.

Possibilidades iniciais:
- Ferramentas empresariais e de produtividade.
- Cursos profissionais.
- Recursos de marketing e administração.
- Ferramentas para criação e gerenciamento de negócios.
- Conteúdos sobre empreendedorismo.
- Oportunidades profissionais.
- Plataformas de estágio e emprego.

A proposta inicial é funcionar como ambiente de descoberta e organização, não como plataforma de contratação ou prestação direta de serviços.

### 4.7. Recursos sociais

A dimensão social deverá estar ativada por padrão, mas permanecer complementar à proposta principal da plataforma.

O uso dos módulos pessoais não deverá depender da participação social.

Possibilidades iniciais:
- Perfil de usuário.
- Biografia e imagem de perfil.
- Exibição de interesses.
- Coleções públicas.
- Compartilhamento de referências.
- Visualização de perfis públicos.
- Configurações de privacidade.

O usuário deverá ter controle sobre o que é público e o que permanece privado. As regras de interação, seguidores, comentários, mensagens, bloqueios e denúncias não estão definidas e não devem ser presumidas.

### 4.8. Personalização e ativação de módulos

Direcionamentos definidos:
- Education e Business serão opcionais e desativados por padrão.
- A área social será ativada por padrão, embora seu uso seja opcional.
- O usuário poderá ativar ou desativar módulos opcionais nas configurações.
- A desativação de um módulo não deverá apagar seus dados.
- A estrutura deverá permitir novos módulos futuramente.

A lista definitiva de módulos padrão e opcionais deverá ser mantida consistente em todos os documentos do projeto.

## 5. Inteligência artificial

A IA deverá participar de diferentes partes da experiência, em vez de ser concebida principalmente como um chatbot.

O chat poderá existir como uma opção adicional de interação direta, mas não deverá ser o centro da plataforma.

### 5.1. Participação integrada

Possíveis responsabilidades:
- Recomendar roupas e combinações no My Closet.
- Sugerir artistas, músicas e conteúdos no My Music.
- Ajudar a organizar coleções.
- Identificar relações entre interesses de módulos diferentes.
- Recomendar produtos, conteúdos e serviços no Explore.
- Auxiliar na organização de informações e atividades.
- Oferecer explicações ou sugestões contextuais dentro dos módulos.

As funções efetivamente aprovadas deverão ser convertidas em requisitos individuais, com critérios de aceitação.

### 5.2. Provedor de IA

Decisão preliminar:
- O provedor/modelo de IA será escolhido e configurado pelo administrador.
- A escolha não será delegada individualmente a cada usuário.
- A integração deverá ser planejada para permitir avaliar ou substituir provedores sem acoplar toda a aplicação a um único serviço.

A disponibilidade, o custo, as condições de uso e as políticas do provedor escolhido deverão ser avaliados antes da integração.

### 5.3. Memória da IA

Direcionamento definido:
- A memória deverá ser gratuita para todos os usuários.
- O usuário não deverá precisar pagar por um serviço de IA externo para ter acesso à memória da plataforma.
- A solução deverá utilizar apenas tecnologias, recursos e serviços permitidos.
- A memória deverá poder apoiar a personalização e a continuidade das recomendações, respeitando privacidade e permissões.

**Distinção técnica importante:** memória e modelo de IA são componentes diferentes. É possível projetar uma memória própria da plataforma, por exemplo utilizando o banco de dados, sem que isso torne gratuito ou ilimitado o processamento de um modelo de IA externo. Portanto, este documento não promete IA ilimitada nem define que todas as operações de IA serão gratuitas.

A implementação da memória, seus limites, retenção, controles do usuário e dados que poderão ser utilizados permanecem pendentes de especificação.

### 5.4. Recomendações

Direcionamento definido:
- Recomendações automáticas.
- Recomendações quando solicitadas pelo usuário.

A personalização poderá considerar interesses e atividades dentro da plataforma, mas o uso de cada tipo de dado deverá depender das regras de privacidade que forem aprovadas.

### 5.5. Autonomia e permissões da IA

Política aprovada conceitualmente:
- Ações internas, autorizadas e reversíveis poderão ser executadas automaticamente.
- Ações destrutivas deverão exigir confirmação.
- Ações públicas ou externas deverão exigir confirmação.
- Ações sensíveis, especialmente as relacionadas à segurança e privacidade, deverão exigir confirmação.

A IA não deverá executar compras automaticamente. Ações e permissões específicas deverão ser mapeadas por funcionalidade, incluindo registro, possibilidade de desfazer e tratamento de falhas.

## 6. Integrações externas

Integrações consideradas:
- Spotify.
- Lojas virtuais.
- Plataformas educacionais.
- Bibliotecas digitais.
- Ferramentas profissionais.
- Outras plataformas de conteúdo e serviços.

A integração poderá ocorrer por API, links ou outros mecanismos oficialmente permitidos.

Cada integração deverá ser analisada individualmente quanto a:
- Disponibilidade de API.
- Permissões e autenticação exigidas.
- Termos de uso e políticas.
- Limites de requisições.
- Dados que podem ser consultados ou armazenados.
- Custos e dependências.
- Comportamento em caso de indisponibilidade.

A plataforma não deverá contornar restrições técnicas ou contratuais dos serviços externos.

## 7. Curadoria e confiabilidade

A plataforma deverá buscar apresentar informações de procedência identificável, especialmente em resultados de lojas, cursos, fontes acadêmicas e ferramentas externas.

Campos que poderão ser utilizados conforme o tipo de referência:
- Nome.
- Categoria.
- Descrição.
- Instituição ou empresa responsável.
- Endereço eletrônico oficial.
- Condição de acesso: gratuito, pago ou freemium.
- Data da última verificação.
- Procedência.
- Identificação de conteúdo patrocinado, quando aplicável.

Deverão ser definidos critérios de curadoria para reduzir exposição a links maliciosos, informações desatualizadas, lojas suspeitas e fontes sem procedência verificável. A presença de um link na plataforma não deverá ser apresentada como garantia absoluta de segurança ou qualidade.

## 8. Diretrizes de interface e experiência

Direcionamentos visuais iniciais:
- Interface moderna e minimalista.
- Possibilidade de tema escuro.
- Organização por módulos.
- Navegação intuitiva.
- Cards visuais para produtos e conteúdos.
- Espaços pessoais e coleções.
- Personalização da página inicial.
- Adaptação a diferentes tamanhos de tela e dispositivos.

A interface deverá preservar a sensação de ambiente pessoal, evitando aparência exclusivamente comercial.

Os detalhes de identidade visual, componentes, acessibilidade e comportamento responsivo ainda deverão ser especificados.

## 9. Direcionamento técnico preliminar

As escolhas abaixo são decisões preliminares fornecidas durante o levantamento. Elas não substituem uma arquitetura técnica validada.

| Área | Direcionamento atual |
|---|---|
| Banco de dados | Supabase |
| Autenticação | Supabase Auth |
| Regras de negócio | PHP |
| Frontend | HTML, CSS e JavaScript, seguindo padrões e boas práticas da Web |
| Agente externo de desenvolvimento | Claude em sua versão normal, como ferramenta de apoio ao desenvolvimento; não será um agente integrado ao produto |
| Prioridade técnica | Segurança |
| Dependências | Evitar bibliotecas, extensões e serviços desnecessários |

### 9.1. Autenticação e credenciais

A direção escolhida é híbrida: Supabase Auth será responsável pela autenticação, enquanto PHP ficará responsável pelas regras de negócio do servidor.

A utilização de `password_hash` foi mencionada como preferência de segurança, mas precisa ser compatibilizada com a decisão de utilizar Supabase Auth. Se as credenciais forem gerenciadas pelo Supabase Auth, não se deverá duplicar o armazenamento de senhas no banco da aplicação sem uma justificativa técnica e de segurança específica.

O algoritmo de hash, a configuração de autenticação, a sessão, a autorização e os fluxos de recuperação de conta deverão ser tratados na especificação técnica, considerando as responsabilidades reais de cada componente.

### 9.2. Separação de responsabilidades

Como direção inicial:
- O frontend deverá cuidar da apresentação e interação.
- O PHP deverá concentrar regras de negócio e operações privilegiadas no servidor.
- O Supabase deverá fornecer os recursos de autenticação e banco de dados definidos na arquitetura.
- Segredos e chaves privadas de serviços externos não deverão ser expostos no frontend.
- As políticas de acesso ao banco deverão ser especificadas e testadas.

A arquitetura final, os mecanismos de comunicação entre componentes e a estratégia de implantação permanecem pendentes.

## 10. Segurança, privacidade e proteção de dados

Segurança é uma prioridade expressa do projeto. Os requisitos detalhados ainda deverão ser levantados, mas a especificação deverá contemplar, no mínimo:
- Autenticação e autorização.
- Separação de dados entre usuários.
- Controle de acesso por função e por recurso.
- Proteção de credenciais e segredos.
- Políticas de acesso ao banco de dados.
- Validação de entradas e tratamento seguro de arquivos.
- Proteção de operações administrativas.
- Registro de eventos relevantes sem exposição indevida de dados.
- Proteção dos dados utilizados pela IA.
- Controle de compartilhamento público.
- Gestão de sessões e recuperação de conta.
- Tratamento de exclusão, exportação e retenção de dados.
- Conformidade com a legislação aplicável, incluindo a LGPD quando pertinente.

Nenhum mecanismo específico deverá ser considerado implementado apenas por estar listado aqui. Cada requisito deverá receber uma solução, justificativa e critério de validação próprios.

## 11. Requisitos preliminares

Esta seção registra necessidades em linguagem inicial. Os itens ainda não possuem critérios completos de aceitação e não devem ser tratados como requisitos finais.

### 11.1. Requisitos funcionais candidatos

| ID | Descrição preliminar | Situação |
|---|---|---|
| RF-C01 | O sistema deverá permitir criação de conta e autenticação de usuários. | Direção confirmada; fluxos pendentes |
| RF-C02 | O sistema deverá oferecer um ambiente pessoal como página inicial. | Direção confirmada |
| RF-C03 | O usuário deverá poder salvar e organizar referências pessoais. | Direção confirmada |
| RF-C04 | O My Closet deverá aceitar itens próprios e itens encontrados externamente. | Direção confirmada |
| RF-C05 | O My Closet deverá permitir adição por pesquisa, link, cadastro manual e imagem. | Direção confirmada |
| RF-C06 | O usuário deverá poder montar outfits manualmente e receber sugestões por IA. | Direção confirmada |
| RF-C07 | O My Music deverá oferecer integração com Spotify quando permitida e tecnicamente disponível. | Direção confirmada; escopo da API pendente |
| RF-C08 | O sistema deverá oferecer coleções que possam reunir diferentes tipos de conteúdo. | Direção confirmada |
| RF-C09 | O Explore deverá combinar catálogo próprio e referências externas. | Direção confirmada |
| RF-C10 | O sistema deverá oferecer recomendações automáticas e sob solicitação. | Direção confirmada |
| RF-C11 | A plataforma deverá oferecer recursos sociais ativados por padrão, com uso opcional. | Direção confirmada; funcionalidades específicas pendentes |
| RF-C12 | Education deverá ser opcional e desativado por padrão. | Direção confirmada |
| RF-C13 | Business deverá ser opcional e desativado por padrão. | Direção confirmada |
| RF-C14 | Desativar temporariamente um módulo não deverá apagar seus dados. | Direção confirmada |
| RF-C15 | A IA deverá participar de diferentes áreas, sem ter o chat como interface central. | Direção confirmada |
| RF-C16 | A IA deverá solicitar confirmação antes de ações destrutivas, públicas, externas ou sensíveis. | Direção confirmada |
| RF-C17 | A memória da IA deverá ser disponibilizada sem cobrança adicional ao usuário. | Direção confirmada; implementação e limites pendentes |
| RF-C18 | O administrador deverá poder definir o provedor/modelo de IA utilizado pela plataforma. | Direção confirmada; governança pendente |

### 11.2. Requisitos não funcionais candidatos

| ID | Descrição preliminar | Situação |
|---|---|---|
| RNF-C01 | A segurança deverá ser considerada prioridade em todas as camadas. | Direção confirmada; métricas pendentes |
| RNF-C02 | A interface deverá adaptar-se a diferentes dispositivos e tamanhos de tela. | Direção inicial |
| RNF-C03 | A plataforma deverá ser modular e expansível. | Direção confirmada; critérios arquiteturais pendentes |
| RNF-C04 | O sistema deverá evitar dependências desnecessárias. | Direção confirmada |
| RNF-C05 | Os dados pessoais deverão ser protegidos e acessíveis somente conforme as permissões definidas. | Direção confirmada; controles pendentes |
| RNF-C06 | Integrações externas deverão respeitar APIs, limites, permissões e termos de uso. | Direção confirmada |
| RNF-C07 | A indisponibilidade de um serviço externo não deverá comprometer indevidamente os módulos independentes. | Candidato a validar |
| RNF-C08 | A aplicação deverá manter consistência entre SDD, documentação de banco e arquitetura. | Direção de documentação |

## 12. Organização da documentação do projeto

A documentação deverá ser separada por responsabilidade, mantendo referências cruzadas e evitando duplicação ou contradição.

Estrutura documental proposta:

| Documento | Responsabilidade |
|---|---|
| `SDD.md` | Visão do produto, requisitos, regras de negócio, atores, casos de uso, fluxos e critérios de aceitação. |
| `BD.md` | Modelo de dados do Supabase, tabelas, colunas, tipos, relacionamentos, índices, integridade e políticas de acesso ao banco. |
| `ARQUITETURA.md` | Componentes, responsabilidades, comunicação, integrações e decisões arquiteturais. |
| `SEGURANCA.md` | Modelo de ameaças, controles, autenticação, autorização, privacidade e procedimentos de segurança. |
| `IA.md` | Provedor, memória, recomendações, permissões, dados utilizados, limites e comportamento da IA. |

Esta estrutura é uma proposta de organização documental. A necessidade e o conteúdo definitivo de cada arquivo deverão ser confirmados. O `BD.md` deverá permanecer separado do SDD, conforme a preferência definida.

## 13. Pendências e decisões que ainda precisam ser tomadas

A existência desta seção é intencional: um documento SDD inicial deve tornar as incertezas visíveis, em vez de preenchê-las com suposições.

### 13.1. Produto e experiência
- Definir com precisão o que aparece na página inicial.
- Definir o escopo mínimo da primeira versão e o que ficará para versões futuras.
- Definir quais categorias pessoais estarão disponíveis inicialmente.
- Definir a navegação e o grau de personalização permitido.
- Definir quais funcionalidades sociais serão incluídas na primeira versão.

### 13.2. Contas, perfis e recursos sociais
- Definir campos de perfil.
- Definir perfis públicos e privados e seus padrões.
- Definir regras de compartilhamento de coleções.
- Decidir se haverá seguidores, comentários, mensagens, curtidas ou outras interações.
- Definir moderação, denúncias, bloqueios e tratamento de abuso.
- Definir permissões detalhadas de visitantes, usuários e administradores.

### 13.3. Explore e curadoria
- Definir como o catálogo próprio será alimentado.
- Definir se usuários poderão sugerir ou cadastrar referências para o catálogo.
- Definir critérios de confiabilidade e frequência de verificação.
- Definir como resultados externos serão pesquisados e atualizados.
- Definir como patrocínios ou possíveis relações comerciais serão identificados.
- Definir como serão tratados links quebrados, produtos indisponíveis e fontes removidas.

### 13.4. IA e memória
- Definir quais dados a IA poderá utilizar em cada módulo.
- Definir controles para ativar, pausar, consultar, corrigir e apagar memórias.
- Definir retenção, limites e ciclo de vida da memória.
- Definir se a memória será estritamente individual e como será isolada por usuário.
- Definir quais operações podem ocorrer automaticamente em cada módulo.
- Definir registro, reversão e tratamento de falhas das ações executadas pela IA.
- Avaliar custos, limites e políticas do provedor escolhido pelo administrador.
- Definir o comportamento da plataforma quando o provedor de IA estiver indisponível.

### 13.5. Privacidade e dados
- Definir categorias de dados coletados e finalidade de cada uma.
- Definir quais dados serão privados por padrão.
- Definir consentimento e controles para personalização e recomendações.
- Definir exportação, exclusão e retenção de dados.
- Definir quais dados poderão ser compartilhados com provedores externos.
- Definir como serão protegidas imagens e outros arquivos enviados pelos usuários.

### 13.6. Regras comerciais e operação
- Definir se haverá monetização e, em caso positivo, quais modelos poderão ser considerados.
- Definir custos operacionais aceitáveis e limites de uso.
- Definir se haverá conteúdo patrocinado e suas regras.
- Definir políticas de suporte, manutenção e disponibilidade.

### 13.7. Especificação técnica
- Validar a arquitetura Supabase Auth + PHP + frontend web.
- Definir como o PHP validará a identidade e as permissões do usuário.
- Definir o uso de Row Level Security (RLS) e políticas do banco.
- Definir armazenamento de imagens e arquivos.
- Definir sessões, tokens, recuperação de conta e proteção contra abuso.
- Definir ambiente de hospedagem, implantação, logs, backups e monitoramento.
- Avaliar limites e custos do Supabase e dos serviços externos.
- Definir requisitos mensuráveis de desempenho, disponibilidade e acessibilidade.

## 14. Próximas etapas do processo SDD

A sequência sugerida para continuar a especificação é:

1. **Privacidade e dados:** definir o que é coletado, armazenado, compartilhado e controlado pelo usuário.
2. **Contas e permissões:** detalhar papéis, perfis, autenticação, autorização e recursos sociais.
3. **Módulos e fluxos:** transformar cada módulo em funcionalidades e fluxos de uso.
4. **Explore e integrações:** especificar catálogo, pesquisa, curadoria e integrações externas.
5. **IA:** detalhar memória, recomendações, permissões e comportamento em falhas.
6. **Requisitos verificáveis:** converter decisões em RF, RNF, regras de negócio e critérios de aceitação.
7. **Revisão de consistência:** verificar conflitos, dependências, riscos e lacunas.
8. **Documentação técnica:** detalhar arquitetura, banco de dados e segurança em documentos separados.
9. **Aprovação:** revisar e aprovar as especificações antes de iniciar implementação.

A ordem poderá ser ajustada caso uma dependência exija tratar determinado assunto antes.

## 15. Orientações para qualquer agente ou pessoa que utilizar este SDD

Quem utilizar este documento como contexto de trabalho deverá:

- Ler o documento inteiro antes de propor alterações ou implementação.
- Distinguir decisões confirmadas, possibilidades e pendências.
- Não transformar sugestões em requisitos aprovados sem validação.
- Não inventar respostas para questões em aberto.
- Apontar contradições e dependências entre requisitos.
- Fazer perguntas objetivas quando uma decisão for necessária.
- Priorizar segurança, privacidade e conformidade com políticas de serviços externos.
- Evitar código, bibliotecas, serviços e complexidade sem justificativa.
- Manter os documentos separados e consistentes.
- Não iniciar a implementação antes da aprovação das especificações correspondentes.

Quando houver incerteza relevante, a atividade correta será registrar a dúvida e solicitar esclarecimento, não presumir uma decisão.

---

## 16. Estado atual do projeto

**O projeto permanece na etapa de levantamento e especificação.**

Já existem decisões conceituais e técnicas preliminares suficientes para iniciar a organização do SDD, mas ainda não há especificação final de todos os módulos, requisitos, regras, permissões ou controles de segurança.

Este documento deverá evoluir por revisões versionadas. Alterações relevantes deverão registrar o que mudou, por que mudou e quais outros requisitos ou documentos são afetados.

**Princípio central:** reunir interesses, conhecimento, referências e descobertas em um único ambiente personalizável, respeitando a individualidade, a privacidade e o controle de cada usuário.


---

## 21. Consolidação da primeira rodada de decisões funcionais — 04/12/2026

Esta seção registra as decisões aprovadas pelo responsável pelo produto durante a primeira rodada de detalhamento. As funcionalidades abaixo permanecem no escopo do YourSpace. A implementação poderá ser organizada em fases técnicas, mas isso não significa remover ou reduzir funcionalidades aprovadas.

### 21.1. Home / Personal Life

- A página inicial será um painel personalizável.
- Deverá oferecer acesso aos módulos, coleções e itens salvos.
- Poderá apresentar recomendações da IA e novidades do Explore.
- O usuário poderá organizar a página conforme suas preferências.

### 21.2. My Closet

- Os itens deverão distinguir peças que o usuário já possui e peças que deseja adquirir.
- O módulo deverá permitir listas de desejos.
- O usuário poderá montar looks manualmente com itens próprios, desejados ou mistos.
- A IA poderá sugerir looks com base nas preferências e no estilo informado ou inferido a partir de dados autorizados.
- As sugestões poderão considerar ocasiões, como escola, festa, passeio e trabalho.
- O usuário continuará podendo criar looks sem utilizar a IA.

### 21.3. My Music

- Além de músicas, artistas e álbuns, o módulo deverá contemplar podcasts e playlists.
- O usuário poderá organizar conteúdos por coleções e categorias personalizadas, como gêneros, favoritos e momentos.
- Quando houver referência ou integração compatível, o conteúdo deverá permitir abertura no Spotify.
- A disponibilidade de operações continuará condicionada às APIs e políticas vigentes do serviço externo.

### 21.4. My Room

- O módulo será um ambiente visual personalizável.
- Poderá receber imagens, pôsteres, referências, músicas, objetos e outros elementos representativos dos interesses do usuário.
- O usuário poderá organizar os elementos no ambiente e personalizar sua aparência.
- Deverá oferecer temas visuais, incluindo opções como minimalista, futurista, gamer, streetwear e artístico, sem impedir personalização manual ou temas próprios.
- O usuário poderá salvar diferentes organizações do ambiente.

### 21.5. Explore

- Deverá oferecer pesquisa manual e recomendações personalizadas.
- As recomendações poderão considerar interesses, preferências e itens salvos, respeitando as permissões aplicáveis.
- O usuário poderá salvar conteúdos encontrados diretamente em My Closet, My Music, My Room ou Collections, conforme o tipo de conteúdo.
- A plataforma deverá identificar ou apresentar a categoria do conteúdo e permitir que o usuário escolha o destino adequado.
- Os links deverão direcionar aos serviços externos responsáveis; o Explore não será tratado como loja própria.

### 21.6. Collections

- O usuário poderá criar, editar e excluir coleções.
- Poderá personalizar nome, descrição e capa.
- Poderá misturar diferentes tipos de conteúdo em uma mesma coleção, incluindo roupas, músicas, artistas, álbuns, podcasts, imagens e links.
- Poderá organizar e reordenar itens.
- Deverá haver opções de privacidade e compartilhamento, respeitando as permissões do proprietário.

### 21.7. Education

- O módulo continuará opcional e desativado por padrão.
- Deverá permitir descobrir fontes confiáveis de pesquisa, bibliotecas, materiais acadêmicos e cursos gratuitos ou pagos.
- O usuário poderá salvar cursos, materiais e links, organizá-los por matérias e assuntos e acompanhar seu progresso.
- Poderá criar listas de conteúdos para estudar posteriormente.

### 21.8. Business

- O módulo continuará opcional e desativado por padrão.
- Deverá permitir organizar projetos, ideias de negócios, referências profissionais, ferramentas, cursos e materiais de empreendedorismo.
- Deverá permitir acompanhar projetos e suas etapas.

### 21.9. Recursos sociais

- A área social ficará ativada por padrão, mas a participação continuará opcional.
- Os usuários poderão configurar perfis públicos ou privados.
- Poderão seguir outros usuários e compartilhar coleções e referências.
- O módulo deverá possuir feed com publicações e coleções compartilhadas por usuários seguidos.
- A privacidade do perfil e de cada conteúdo deverá ser respeitada; perfil público não torna automaticamente todos os dados públicos.
- Não estão aprovados por esta rodada recursos adicionais como mensagens privadas, comentários, curtidas ou chat social.

### 21.10. Inteligência artificial e memória

- A IA deverá atuar integrada aos módulos e não será centrada em um chatbot. O chat poderá existir como opção complementar.
- Poderá analisar interesses e atividades autorizadas para identificar preferências e adaptar recomendações, organização e sugestões.
- O usuário poderá visualizar, editar e excluir informações da memória da IA, inclusive limpar a memória.
- O usuário poderá configurar separadamente quais módulos e informações a IA poderá acessar.
- A IA poderá executar ações internas autorizadas, como criar coleções, organizar itens, salvar referências e atualizar preferências.
- Ações internas reversíveis poderão ser automáticas quando previamente autorizadas.
- Ações destrutivas, públicas, externas ou sensíveis exigirão confirmação.
- A IA não poderá realizar compras automaticamente.
- Deverá existir histórico das ações da IA, com data, horário, descrição e módulo afetado, além de opção de desfazer quando tecnicamente reversível.
- A memória será gratuita para o usuário, sem cobrança adicional específica pelo recurso. Isso não representa promessa de processamento ilimitado ou de uso ilimitado de provedores externos.
- O provedor e o modelo continuarão sendo selecionados pelo administrador.

### 21.11. Administração

O painel administrativo deverá permitir:
- Gerenciar usuários e permissões.
- Gerenciar módulos e categorias.
- Administrar conteúdos e referências do Explore.
- Analisar e tratar denúncias sociais.
- Configurar provedor e modelo de IA.
- Consultar relatórios e estatísticas da plataforma.
- Filtrar relatórios por período, módulo e tipo de atividade.
- Comparar períodos e exportar resultados.
- Consultar indicadores agregados, como usuários cadastrados/ativos, uso dos módulos, conteúdos populares, atividade social e uso dos recursos de IA.

Relatórios deverão minimizar dados pessoais e respeitar controles de acesso.

### 21.12. Notificações

O sistema deverá oferecer notificações centralizadas para eventos relevantes, incluindo recomendações da IA, novos seguidores, interações sociais, atualizações de cursos, atividades de coleções e avisos da plataforma. O usuário poderá configurar os tipos de notificação e marcar notificações como lidas ou não lidas.

### 21.13. Pesquisa global

- Deverá existir pesquisa global acessível pela interface principal.
- A pesquisa poderá localizar conteúdos dos módulos, coleções, usuários e publicações públicas, cursos, materiais, projetos e referências.
- Deverá oferecer filtros por categoria.
- Os resultados deverão respeitar permissões, privacidade e visibilidade.

### 21.14. Configurações

Deverá existir área central de configurações para:
- Aparência e temas visuais.
- Idioma.
- Notificações.
- Privacidade.
- Ativação e desativação de módulos opcionais.
- Permissões e personalização da IA.
- Dados e segurança da conta.

As preferências deverão persistir entre sessões e dispositivos.

### 21.15. Segurança, sessões e dados pessoais

- O sistema deverá oferecer autenticação em duas etapas (2FA), gerenciamento de sessões e encerramento individual ou global de outras sessões.
- Deverá oferecer avisos de atividades suspeitas e fluxos seguros de recuperação de conta.
- O usuário poderá solicitar exportação de seus dados, incluindo itens, coleções, referências, preferências e demais dados pessoais aplicáveis.
- O usuário poderá solicitar exclusão da conta, com informação clara sobre dados excluídos e dados que eventualmente precisem ser retidos por obrigação legal ou de segurança.
- Deverão existir procedimentos de backup e recuperação operados pela plataforma, sem confundir backup administrativo com restauração irrestrita solicitada pelo usuário.

### 21.16. Acesso, dispositivos e idiomas

- A primeira entrega será uma plataforma web acessada pelo navegador, responsiva para computadores, celulares e tablets.
- A mesma conta e os dados deverão ser sincronizados entre dispositivos.
- Aplicativos nativos e instalação como PWA não fazem parte do escopo atual; poderão ser avaliados futuramente.
- O idioma inicial será português do Brasil.
- A arquitetura deverá permitir adicionar outros idiomas futuramente, mas traduções adicionais não fazem parte da primeira entrega.

### 21.17. Resiliência e status da plataforma

- A indisponibilidade de um serviço externo não deverá interromper módulos que não dependam dele.
- Falhas do provedor de IA não deverão impedir funcionalidades que não necessitem de IA.
- A plataforma deverá informar indisponibilidades relevantes de integrações.
- Deverá existir página pública de status, acessível sem login, com estado dos serviços, avisos de manutenção, histórico de incidentes e comunicados de atualização.

## 22. Requisitos funcionais consolidados da primeira rodada

Os requisitos abaixo consolidam as decisões aprovadas. IDs são estáveis para rastreabilidade; requisitos ainda dependentes de decisões técnicas deverão receber critérios de aceitação detalhados antes da implementação.

| ID | Requisito funcional |
|---|---|
| RF-001 | O sistema deverá permitir criar conta, autenticar e recuperar acesso por mecanismos seguros. |
| RF-002 | O sistema deverá apresentar uma Home personalizável com acesso aos módulos, itens, coleções, recomendações e novidades do Explore. |
| RF-003 | O sistema deverá permitir cadastrar, pesquisar, classificar e salvar itens pessoais em módulos compatíveis. |
| RF-004 | O My Closet deverá distinguir itens possuídos e desejados e permitir listas de desejos. |
| RF-005 | O My Closet deverá permitir criar e organizar looks com itens possuídos, desejados ou mistos. |
| RF-006 | A IA deverá sugerir looks considerando preferências autorizadas e ocasiões informadas ou selecionadas pelo usuário. |
| RF-007 | O My Music deverá organizar músicas, artistas, álbuns, podcasts e playlists, com categorias e coleções personalizadas. |
| RF-008 | O sistema deverá integrar ou vincular conteúdos musicais ao Spotify conforme recursos oficialmente disponíveis e autorizados. |
| RF-009 | O My Room deverá permitir compor e personalizar um ambiente visual com elementos pessoais e temas. |
| RF-010 | O Explore deverá oferecer pesquisa manual e recomendações personalizadas de conteúdos e referências. |
| RF-011 | O usuário deverá poder salvar conteúdos do Explore em módulos pessoais ou coleções compatíveis. |
| RF-012 | O sistema deverá permitir criar, editar, excluir, personalizar e organizar coleções com tipos mistos de conteúdo. |
| RF-013 | O Education deverá permitir descobrir, salvar e organizar fontes, cursos e materiais, além de acompanhar progresso. |
| RF-014 | O Business deverá permitir organizar projetos, ideias, referências, ferramentas e materiais profissionais, com acompanhamento de etapas. |
| RF-015 | O sistema deverá permitir configurar módulos opcionais, mantendo Education e Business desativados por padrão e preservando seus dados quando desativados. |
| RF-016 | O sistema deverá oferecer perfis públicos ou privados, seguimento de usuários, compartilhamento autorizado e feed social. |
| RF-017 | O sistema deverá respeitar a visibilidade individual de perfis e conteúdos em todas as consultas, pesquisas e compartilhamentos. |
| RF-018 | A IA deverá oferecer recomendações automáticas e sob solicitação nos módulos autorizados. |
| RF-019 | O usuário deverá poder consultar, editar, excluir e limpar sua memória de IA. |
| RF-020 | O usuário deverá configurar permissões de acesso da IA por módulo e por categoria de informação. |
| RF-021 | A IA deverá executar ações internas autorizadas, respeitando confirmação obrigatória para ações destrutivas, públicas, externas ou sensíveis. |
| RF-022 | O sistema deverá registrar ações da IA e permitir desfazer ações reversíveis quando possível. |
| RF-023 | O administrador deverá gerenciar usuários, permissões, módulos, categorias, catálogo, denúncias e configuração do provedor de IA. |
| RF-024 | O administrador deverá consultar, filtrar, comparar e exportar relatórios e estatísticas autorizados. |
| RF-025 | O sistema deverá gerar notificações configuráveis sobre eventos relevantes. |
| RF-026 | O sistema deverá oferecer pesquisa global com filtros e respeito às permissões de acesso. |
| RF-027 | O sistema deverá oferecer configurações centrais de aparência, idioma, privacidade, notificações, módulos, IA e conta. |
| RF-028 | O sistema deverá oferecer 2FA, gerenciamento de sessões e encerramento de sessões. |
| RF-029 | O usuário deverá poder solicitar exportação de seus dados e exclusão de sua conta. |
| RF-030 | O sistema deverá disponibilizar a experiência web responsiva e sincronizar dados entre dispositivos autenticados. |
| RF-031 | O sistema deverá disponibilizar página pública de status e comunicados operacionais. |
| RF-032 | O sistema deverá manter módulos independentes de falhas em serviços externos sempre que tecnicamente possível. |

## 23. Requisitos não funcionais consolidados

| ID | Requisito não funcional |
|---|---|
| RNF-001 | Segurança e privacidade deverão ser consideradas desde a arquitetura, incluindo autenticação, autorização, proteção de segredos e isolamento de dados. |
| RNF-002 | A aplicação deverá ser responsiva e utilizável em navegadores modernos em computadores, celulares e tablets. |
| RNF-003 | Os dados e preferências do usuário deverão permanecer sincronizados entre dispositivos após autenticação. |
| RNF-004 | A arquitetura deverá ser modular e permitir expansão de categorias, módulos e idiomas sem reestruturação desnecessária. |
| RNF-005 | A indisponibilidade de uma integração externa deverá ter impacto limitado aos recursos que dependem dela. |
| RNF-006 | A plataforma deverá informar falhas relevantes e disponibilizar status público dos serviços. |
| RNF-007 | Dados pessoais, memórias, arquivos e conteúdos privados deverão ter acesso restrito ao proprietário e a papéis autorizados. |
| RNF-008 | A implementação deverá observar a LGPD e demais obrigações aplicáveis, com mecanismos de transparência, exportação, correção e exclusão quando cabíveis. |
| RNF-009 | A integração com serviços externos deverá respeitar APIs, permissões, termos, limites e políticas vigentes. |
| RNF-010 | Segredos, tokens e chaves privilegiadas não poderão ser expostos no frontend, em repositórios públicos ou em registros de aplicação. |
| RNF-011 | A interface deverá manter consistência de navegação e comportamento entre tamanhos de tela e dispositivos compatíveis. |
| RNF-012 | A plataforma deverá manter documentação sincronizada com requisitos, arquitetura, banco e implementação. |

## 24. Regras de negócio consolidadas

- **RN-001 — Escopo:** todas as funcionalidades aprovadas neste SDD permanecem no escopo do produto; fases de entrega não autorizam omissão definitiva.
- **RN-002 — Módulos opcionais:** Education e Business iniciam desativados; desativar um módulo não apaga os dados associados.
- **RN-003 — Social:** a área social inicia ativada, mas a participação e o compartilhamento são opcionais.
- **RN-004 — Privacidade:** visibilidade pública de perfil não torna automaticamente públicos todos os recursos do usuário.
- **RN-005 — My Closet:** itens possuídos e desejados são estados distintos e ambos podem compor looks.
- **RN-006 — IA:** acesso da IA aos dados depende de permissões configuradas pelo usuário e das permissões do próprio conteúdo.
- **RN-007 — Confirmação:** ações destrutivas, públicas, externas ou sensíveis exigem confirmação explícita.
- **RN-008 — Compras:** a IA não pode concluir compras automaticamente.
- **RN-009 — Memória:** o recurso de memória não terá cobrança adicional específica ao usuário; limites operacionais e de processamento deverão ser transparentes.
- **RN-010 — Integrações:** indisponibilidade de serviço externo não deverá bloquear funcionalidades independentes.
- **RN-011 — Plataforma inicial:** acesso via navegador; PWA e aplicativos nativos não integram o escopo atual.
- **RN-012 — Idioma:** português do Brasil será o idioma inicial; estrutura preparada para internacionalização futura.
- **RN-013 — Status:** a página de status será pública e não exigirá autenticação.
- **RN-014 — Exportação e exclusão:** solicitações de dados deverão seguir políticas de segurança, retenção e obrigações legais.

## 25. Pontos ainda pendentes de detalhamento

A aprovação desta rodada não elimina decisões necessárias antes da implementação. Permanecem pendentes, entre outros:
- Fluxos completos e critérios de aceitação por requisito.
- Campos de perfil, nomes de usuário e níveis administrativos.
- Regras detalhadas de seguidores, solicitações para perfis privados, bloqueios e denúncias.
- Formatos, limites e regras de arquivos e imagens.
- Catálogo, taxonomia, curadoria e critérios de confiabilidade do Explore.
- Detalhes de sincronização e permissões da API do Spotify.
- Estrutura, retenção, limites e política de consentimento da memória de IA.
- Matriz de permissões e classificação de cada ação da IA.
- Regras de notificações e preferências por canal.
- Escopo e formato de exportação de dados.
- Procedimentos de backup, restauração e exclusão.
- Métricas, retenção e controles de acesso dos relatórios administrativos.
- Metas mensuráveis de disponibilidade, desempenho, acessibilidade e recuperação.
- Arquitetura técnica detalhada e critérios de implantação.

## 26. Estado atualizado

A primeira rodada de levantamento funcional foi consolidada. O escopo funcional aprovado está registrado nas seções 21 a 24. O projeto ainda não está autorizado para implementação automática: os pontos pendentes da seção 25 deverão ser detalhados, e as decisões técnicas e de segurança deverão ser validadas antes de código, migrations ou configuração de produção.
