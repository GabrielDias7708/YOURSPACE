# SDD — Especificação Orientada por Desenvolvimento
## Plataforma Digital de Interesses, Descobertas e Organização Pessoal

**Documento:** SDD.md  
**Versão:** 0.2 — levantamento inicial consolidado  
**Status:** Documento-base para especificação; não aprovado como especificação final  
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
