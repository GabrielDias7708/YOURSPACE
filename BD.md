# BD — Modelo de Banco de Dados
## Plataforma Digital de Interesses, Descobertas e Organização Pessoal

**Documento:** BD.md  
**Versão:** 0.2 — modelo conceitual alinhado à primeira rodada funcional  
**Status:** Modelo conceitual atualizado; entidades e políticas ainda não aprovadas para implementação  
**Banco de dados pretendido:** Supabase / PostgreSQL  
**Autenticação:** Supabase Auth  
**Regras de negócio:** PHP no servidor  
**Data:** 04/12/2026

---

## 1. Finalidade

Este documento descreve uma proposta inicial para organizar os dados da plataforma. Seu objetivo é servir como base para discutir entidades, relacionamentos, permissões, integridade e políticas de acesso antes de criar tabelas definitivas ou executar migrations.

O modelo considera os módulos e decisões conceituais registrados no `SDD.md`, mas não deve ser interpretado como esquema final.

**Não executar este modelo diretamente em produção.** Tipos, colunas, restrições, índices, políticas RLS, triggers, funções e regras de exclusão deverão ser revisados e aprovados antes da implementação.

## 2. Princípios de modelagem

1. **Separação por responsabilidade:** cada tabela deve representar uma entidade ou relação clara.
2. **Isolamento por usuário:** dados privados devem estar associados ao usuário proprietário e protegidos por RLS.
3. **Autenticação centralizada:** Supabase Auth deverá gerenciar credenciais e identidade.
4. **Sem duplicação de senhas:** não criar coluna própria para senha nem armazenar hashes duplicados se Supabase Auth for o responsável pela autenticação.
5. **Modularidade:** os dados devem permitir adicionar módulos e categorias sem remodelar toda a estrutura.
6. **Integrações externas controladas:** guardar identificadores e links externos necessários, respeitando os termos de cada serviço.
7. **Privacidade por padrão:** visibilidade pública deve ser explícita, não presumida.
8. **Integridade:** relações importantes devem utilizar chaves estrangeiras e restrições adequadas.
9. **Auditoria proporcional:** registrar operações relevantes sem armazenar segredos ou dados sensíveis desnecessários.
10. **Evolução versionada:** alterações no modelo deverão ser documentadas e aplicadas por migrations revisadas.

## 3. Visão geral das áreas de dados

O modelo preliminar está dividido nos seguintes grupos:

| Grupo | Responsabilidade |
|---|---|
| Identidade e perfil | Relacionar usuários autenticados aos dados de perfil da aplicação. |
| Preferências e módulos | Registrar módulos ativados e preferências individuais. |
| Categorias e catálogo | Organizar categorias e referências administradas pela plataforma. |
| Itens pessoais | Guardar itens salvos, referências e itens que o usuário possui ou deseja. |
| Coleções e outfits | Organizar conjuntos de itens e combinações de roupas. |
| Integrações | Relacionar registros a serviços externos, como Spotify e lojas. |
| Social | Controlar perfis públicos, compartilhamentos e relações sociais, caso aprovadas. |
| IA | Registrar memórias, recomendações e ações da IA, com controles de privacidade. |
| Administração e auditoria | Apoiar operações administrativas e registrar eventos relevantes. |

## 4. Identidade, autenticação e perfil

### 4.1. `auth.users` — identidade do Supabase

A tabela de usuários do Supabase Auth será a fonte de identidade e autenticação.

A aplicação deverá referenciar o identificador do usuário autenticado, sem copiar senhas ou hashes para tabelas próprias.

### 4.2. `profiles` — perfil da aplicação

Armazena informações de perfil necessárias à experiência da plataforma.

Colunas candidatas:

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `id` | UUID, PK e FK | Mesmo identificador do usuário em `auth.users`. |
| `username` | TEXT | Nome de usuário único, se essa regra for aprovada. |
| `display_name` | TEXT | Nome público ou de exibição. |
| `bio` | TEXT | Biografia opcional. |
| `avatar_path` | TEXT | Caminho do arquivo de avatar no Storage. |
| `profile_visibility` | TEXT/ENUM | Visibilidade do perfil; valores a definir. |
| `created_at` | TIMESTAMPTZ | Data de criação. |
| `updated_at` | TIMESTAMPTZ | Última atualização. |

**Observações:**
- Não guardar senha nesta tabela.
- Definir se `username` será obrigatório e como tratar alterações e nomes reservados.
- O perfil não deve expor automaticamente dados privados.
- Campos públicos e privados deverão ser separados logicamente ou protegidos por políticas e views apropriadas.

### 4.3. Papéis administrativos

O papel administrativo não deverá ser definido por um campo que o próprio usuário possa alterar livremente.

A estratégia de papéis — por exemplo, claims confiáveis, tabela de associação administrativa protegida ou mecanismo equivalente — deverá ser escolhida na arquitetura. A autorização deverá ser validada no servidor e, quando aplicável, também nas políticas do banco.

## 5. Módulos e preferências

### 5.1. `modules`

Catálogo dos módulos disponíveis na plataforma.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `id` | UUID ou BIGINT, PK | Identificador. |
| `code` | TEXT, UNIQUE | Código estável, como `personal_life`, `explore`, `education`. |
| `name` | TEXT | Nome de exibição. |
| `description` | TEXT | Descrição. |
| `default_enabled` | BOOLEAN | Indica se inicia ativado por padrão. |
| `is_available` | BOOLEAN | Disponibilidade global do módulo. |
| `created_at` | TIMESTAMPTZ | Criação. |

### 5.2. `user_module_settings`

Preferências individuais de ativação dos módulos.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `user_id` | UUID, FK | Usuário proprietário. |
| `module_id` | FK | Módulo configurado. |
| `is_enabled` | BOOLEAN | Ativado ou desativado para o usuário. |
| `updated_at` | TIMESTAMPTZ | Última alteração. |

**Chave primária candidata:** (`user_id`, `module_id`).

Direcionamentos já definidos:
- Education e Business começam desativados por padrão.
- Recursos sociais começam ativados por padrão, mas sua utilização é opcional.
- Desativar um módulo não deverá apagar os dados associados a ele.

A lista final de módulos e a forma de representar recursos sociais na tabela de módulos ainda deverão ser confirmadas.

### 5.3. `user_preferences`

Preferências gerais da conta, sem misturar configurações específicas de cada módulo.

Colunas candidatas:
- `user_id` — UUID, PK/FK.
- `theme` — preferência visual, se aplicável.
- `locale` — idioma.
- `timezone` — fuso horário.
- `created_at`.
- `updated_at`.

Novas preferências deverão ser adicionadas conforme requisitos reais. Evitar criar uma tabela genérica de configurações sem definir validação e estrutura dos valores.

## 6. Categorias e catálogo da plataforma

### 6.1. `categories`

Categorias utilizadas para organizar itens e conteúdos.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `id` | UUID, PK | Identificador. |
| `parent_id` | UUID, FK nullable | Categoria superior, permitindo hierarquia. |
| `module_id` | FK nullable | Módulo relacionado, se houver. |
| `name` | TEXT | Nome da categoria. |
| `slug` | TEXT | Identificador legível e estável. |
| `description` | TEXT | Descrição. |
| `is_active` | BOOLEAN | Disponibilidade. |
| `created_at` | TIMESTAMPTZ | Criação. |

A hierarquia deverá impedir ciclos e deverá possuir regras para exclusão e reorganização.

### 6.2. `catalog_entries`

Referências administradas pela plataforma e apresentadas no Explore ou em diretórios de módulos.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `id` | UUID, PK | Identificador interno. |
| `category_id` | UUID, FK | Categoria. |
| `title` | TEXT | Nome da referência. |
| `description` | TEXT | Descrição. |
| `entry_type` | TEXT/ENUM | Produto, curso, fonte, serviço, ferramenta ou outro tipo aprovado. |
| `provider_name` | TEXT | Empresa, instituição, artista ou responsável. |
| `access_model` | TEXT/ENUM | Gratuito, pago, freemium ou desconhecido, quando aplicável. |
| `status` | TEXT/ENUM | Rascunho, publicado, suspenso ou arquivado. |
| `is_sponsored` | BOOLEAN | Indica patrocínio, se aplicável. |
| `created_by` | UUID, FK nullable | Administrador responsável pelo cadastro. |
| `verified_at` | TIMESTAMPTZ nullable | Última verificação. |
| `created_at` | TIMESTAMPTZ | Criação. |
| `updated_at` | TIMESTAMPTZ | Atualização. |

O catálogo deverá conter apenas dados cuja inclusão e manutenção sejam permitidas. O significado de “verificado” e os critérios de publicação deverão ser definidos no SDD.

### 6.3. `external_links`

Permite associar uma ou mais páginas externas a uma referência do catálogo ou a um item pessoal.

Colunas candidatas:
- `id` — UUID, PK.
- `catalog_entry_id` — FK nullable.
- `user_item_id` — FK nullable.
- `service_id` — FK nullable.
- `url` — TEXT.
- `link_type` — TEXT/ENUM.
- `is_official` — BOOLEAN nullable.
- `last_checked_at` — TIMESTAMPTZ nullable.
- `created_at` — TIMESTAMPTZ.

Deverá existir uma regra para garantir que cada registro esteja associado ao tipo de entidade correto. URLs devem ser validadas no servidor; não confiar em endereços fornecidos diretamente pelo cliente.

## 7. Itens pessoais

### 7.1. `user_items`

Representa itens e referências salvos pelo usuário. A estrutura genérica permite suportar diferentes módulos sem criar uma tabela inteiramente separada para cada categoria.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `id` | UUID, PK | Identificador do item pessoal. |
| `user_id` | UUID, FK | Proprietário. |
| `category_id` | UUID, FK nullable | Categoria. |
| `catalog_entry_id` | UUID, FK nullable | Referência ao catálogo, se houver. |
| `module_code` | TEXT | Módulo de origem, a validar contra catálogo de módulos. |
| `item_type` | TEXT/ENUM | Tipo de item ou conteúdo. |
| `title` | TEXT | Nome do item. |
| `description` | TEXT | Descrição pessoal. |
| `source_type` | TEXT/ENUM | Manual, catálogo, link externo, integração ou upload. |
| `ownership_status` | TEXT/ENUM nullable | Possuído, desejado, referência ou outro estado aprovado. |
| `brand_or_creator` | TEXT nullable | Marca, artista ou criador. |
| `metadata` | JSONB | Atributos específicos e validados por tipo. |
| `visibility` | TEXT/ENUM | Privado ou opção de compartilhamento aprovada. |
| `created_at` | TIMESTAMPTZ | Criação. |
| `updated_at` | TIMESTAMPTZ | Atualização. |

**Cuidados de modelagem:**
- `metadata` não deverá virar um depósito irrestrito de qualquer informação. Cada tipo de item deverá possuir estrutura validada no servidor.
- Informações que exigirem filtros, relacionamentos ou integridade próprios deverão migrar para colunas ou tabelas específicas.
- O estado de posse é especialmente relevante para My Closet, mas outros módulos poderão precisar de estados próprios.
- O `user_id` deverá ser obrigatório para itens privados.

### 7.2. `user_item_media`

Arquivos e imagens associados aos itens pessoais.

Colunas candidatas:
- `id` — UUID, PK.
- `user_item_id` — UUID, FK.
- `storage_path` — TEXT.
- `media_type` — TEXT/ENUM.
- `alt_text` — TEXT nullable.
- `display_order` — INTEGER.
- `created_at` — TIMESTAMPTZ.

Os arquivos deverão ser armazenados em Supabase Storage ou serviço aprovado; o banco guardará os caminhos e metadados necessários, não o arquivo binário diretamente.

O acesso aos arquivos deverá acompanhar as permissões do item proprietário. Tipos, tamanho máximo, processamento, remoção e verificação de arquivos ainda deverão ser definidos.

## 8. Coleções e outfits

### 8.1. `collections`

Representa coleções criadas pelos usuários.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `id` | UUID, PK | Identificador. |
| `user_id` | UUID, FK | Proprietário. |
| `title` | TEXT | Nome da coleção. |
| `description` | TEXT | Descrição. |
| `visibility` | TEXT/ENUM | Privada ou compartilhável conforme regras aprovadas. |
| `cover_path` | TEXT nullable | Imagem de capa. |
| `created_at` | TIMESTAMPTZ | Criação. |
| `updated_at` | TIMESTAMPTZ | Atualização. |

### 8.2. `collection_items`

Tabela associativa entre coleções e itens pessoais.

| Coluna | Tipo sugerido | Finalidade |
|---|---|---|
| `collection_id` | UUID, FK | Coleção. |
| `user_item_id` | UUID, FK | Item associado. |
| `display_order` | INTEGER | Ordem de exibição. |
| `added_at` | TIMESTAMPTZ | Data de inclusão. |

**Chave primária candidata:** (`collection_id`, `user_item_id`).

A aplicação deverá validar que o usuário tem autorização sobre a coleção e o item. Se a plataforma permitir salvar diretamente referências de catálogo em coleções sem criar um `user_item`, será necessário ajustar este relacionamento ou criar uma entidade associativa que aceite ambos os tipos de referência.

### 8.3. `outfits`

Registra combinações de roupas criadas pelo usuário ou sugeridas pela IA.

Colunas candidatas:
- `id` — UUID, PK.
- `user_id` — UUID, FK.
- `title` — TEXT.
- `description` — TEXT nullable.
- `creation_method` — TEXT/ENUM: manual, IA ou outro método aprovado.
- `visibility` — TEXT/ENUM.
- `created_at`.
- `updated_at`.

### 8.4. `outfit_items`

Relaciona os itens que compõem um outfit.

Colunas candidatas:
- `outfit_id` — UUID, FK.
- `user_item_id` — UUID, FK.
- `display_order` — INTEGER.
- `position_label` — TEXT nullable, por exemplo, parte superior ou calçado.

**Chave primária candidata:** (`outfit_id`, `user_item_id`).

Deverá ser possível validar que os itens pertencem ao usuário ou que foram disponibilizados de maneira autorizada. A inclusão de produtos apenas desejados em outfits deverá ser confirmada como regra de negócio.

## 9. Música e integração com Spotify

### 9.1. `connected_services`

Registra conexões autorizadas entre a conta do usuário e serviços externos.

Colunas candidatas:
- `id` — UUID, PK.
- `user_id` — UUID, FK.
- `service_code` — TEXT.
- `external_account_id` — TEXT nullable.
- `connection_status` — TEXT/ENUM.
- `connected_at` — TIMESTAMPTZ nullable.
- `last_sync_at` — TIMESTAMPTZ nullable.

Tokens de acesso e atualização, quando necessários, deverão ser tratados em armazenamento seguro no servidor, com proteção adequada. Não armazenar tokens em texto aberto acessível ao frontend ou em tabelas com políticas permissivas.

### 9.2. `external_content_refs`

Representa referências a conteúdos mantidos por plataformas externas, como artistas, álbuns e músicas.

Colunas candidatas:
- `id` — UUID, PK.
- `service_id` — FK.
- `external_content_id` — TEXT.
- `content_type` — TEXT/ENUM.
- `title` — TEXT.
- `external_url` — TEXT.
- `metadata` — JSONB validado.
- `last_synced_at` — TIMESTAMPTZ nullable.

Deverá existir uma restrição única adequada, por exemplo por serviço, identificador externo e tipo de conteúdo.

### 9.3. `user_external_content`

Relaciona o usuário às referências externas que salvou.

Colunas candidatas:
- `user_id` — UUID, FK.
- `external_content_ref_id` — UUID, FK.
- `saved_at` — TIMESTAMPTZ.
- `personal_note` — TEXT nullable.

A disponibilidade de dados, reprodução, sincronização e outros recursos dependerá das permissões e políticas da API do Spotify. O modelo não pressupõe acesso irrestrito.

## 10. Recursos sociais

A dimensão social está prevista como ativada por padrão, mas o conjunto de funcionalidades ainda não foi fechado. Por isso, as tabelas abaixo são candidatas e não devem ser criadas até que os recursos correspondentes sejam aprovados.

### 10.1. `follows` — opcional

Relacionamento entre usuários que acompanham perfis.

Colunas candidatas:
- `follower_id` — UUID, FK para perfil.
- `followed_id` — UUID, FK para perfil.
- `created_at` — TIMESTAMPTZ.

Impedir auto-seguimento e duplicidade. Definir como perfis privados autorizam solicitações, se essa funcionalidade for aprovada.

### 10.2. `content_shares` — opcional

Registra compartilhamentos de coleções ou referências.

Colunas candidatas:
- `id` — UUID, PK.
- `owner_id` — UUID, FK.
- `resource_type` — TEXT/ENUM.
- `resource_id` — UUID.
- `visibility` — TEXT/ENUM.
- `created_at` — TIMESTAMPTZ.

A estratégia de compartilhamento deverá ser projetada para impedir que um identificador de recurso permita contornar as permissões do proprietário. Não usar apenas a ocultação de links como controle de acesso.

Comentários, mensagens, curtidas, denúncias e bloqueios não foram confirmados e não fazem parte do modelo inicial.

## 11. Inteligência artificial

As tabelas desta seção são propostas conceituais. O desenho final depende das decisões sobre memória, privacidade, retenção, provedor e dados permitidos.

### 11.1. `ai_memories`

Memórias associadas a um usuário.

Colunas candidatas:
- `id` — UUID, PK.
- `user_id` — UUID, FK.
- `memory_type` — TEXT/ENUM.
- `content` — TEXT ou estrutura protegida, conforme o tipo.
- `source` — TEXT/ENUM, indicando a origem da informação.
- `created_at` — TIMESTAMPTZ.
- `updated_at` — TIMESTAMPTZ.
- `expires_at` — TIMESTAMPTZ nullable, se houver expiração.

**Requisitos importantes:**
- Memórias deverão ser isoladas por usuário.
- O usuário deverá possuir controles para consultar, corrigir e apagar memórias, conforme política a definir.
- Não registrar segredos, credenciais ou informações desnecessárias.
- Definir como será obtido e registrado o consentimento quando necessário.
- Definir retenção e exclusão.
- O conteúdo não deverá ser utilizado para treinamento de provedores externos sem base legal, transparência e autorização aplicáveis.

A decisão de que a memória será gratuita significa ausência de cobrança adicional ao usuário; não significa armazenamento ilimitado, processamento ilimitado ou custo operacional inexistente.

### 11.2. `ai_recommendations`

Registra recomendações produzidas pela IA, se houver necessidade de histórico persistente.

Colunas candidatas:
- `id` — UUID, PK.
- `user_id` — UUID, FK.
- `module_code` — TEXT.
- `recommendation_type` — TEXT.
- `payload` — JSONB validado.
- `status` — TEXT/ENUM: apresentada, aceita, ignorada, expirada ou outro estado aprovado.
- `created_at` — TIMESTAMPTZ.
- `expires_at` — TIMESTAMPTZ nullable.

O payload deverá evitar armazenar dados excessivos ou conteúdo sensível. Definir prazo de retenção e se o histórico será visível ao usuário.

### 11.3. `ai_action_logs`

Registro de ações solicitadas ou executadas pela IA.

Colunas candidatas:
- `id` — UUID, PK.
- `user_id` — UUID, FK.
- `action_type` — TEXT.
- `target_type` — TEXT nullable.
- `target_id` — UUID nullable.
- `execution_status` — TEXT/ENUM.
- `requires_confirmation` — BOOLEAN.
- `confirmed_at` — TIMESTAMPTZ nullable.
- `executed_at` — TIMESTAMPTZ nullable.
- `created_at` — TIMESTAMPTZ.

O log deverá armazenar somente o necessário para auditoria. Evitar gravar prompts completos, tokens, dados privados ou conteúdo sensível sem justificativa.

A política funcional já definida exige confirmação para ações destrutivas, públicas, externas ou sensíveis. A classificação exata de cada ação deverá ser mantida na camada de regras de negócio e validada no servidor, não confiada apenas ao modelo de IA.

### 11.4. Configuração do provedor

O provedor/modelo será escolhido pelo administrador. Credenciais de API deverão permanecer em armazenamento seguro de servidor ou mecanismo de secrets aprovado, nunca em tabelas públicas nem no frontend.

Uma tabela administrativa de configuração só deverá guardar identificadores e parâmetros não secretos quando necessário. Segredos devem ser geridos fora do acesso comum ao banco.

## 12. Administração, curadoria e auditoria

### 12.1. `catalog_reviews` — candidata

Poderá registrar verificações de referências do catálogo.

Campos possíveis:
- `id`.
- `catalog_entry_id`.
- `reviewed_by`.
- `result`.
- `notes`.
- `reviewed_at`.

Definir se o histórico de verificação será necessário ou se apenas a última verificação será suficiente.

### 12.2. `audit_events` — candidata

Registro de eventos administrativos e de segurança relevantes.

Campos possíveis:
- `id`.
- `actor_user_id`.
- `event_type`.
- `target_type`.
- `target_id`.
- `created_at`.
- `metadata` limitada e sem segredos.

O acesso deverá ser restrito. A política de retenção e os eventos que realmente exigem auditoria deverão ser definidos.

## 13. Relacionamentos principais

Visão simplificada das relações propostas:

```text
auth.users
   |
   +--- profiles
   |
   +--- user_preferences
   |
   +--- user_module_settings --- modules
   |
   +--- user_items --- categories
   |        |
   |        +--- user_item_media
   |        |
   |        +--- collection_items --- collections
   |        |
   |        +--- outfit_items --- outfits
   |
   +--- connected_services --- external_content_refs
   |                                  |
   |                                  +--- user_external_content
   |
   +--- ai_memories
   +--- ai_recommendations
   +--- ai_action_logs

categories
   |
   +--- catalog_entries
             |
             +--- external_links
```

O diagrama é conceitual. Relações polimórficas, como `target_type` + `target_id`, exigem validação adicional porque não podem ser protegidas por uma única chave estrangeira convencional.

## 14. Segurança e Row Level Security (RLS)

RLS deverá ser habilitado nas tabelas expostas pela API do Supabase. A política final deverá ser testada com usuários diferentes, sessão ausente e papel administrativo.

### 14.1. Diretrizes para dados privados

Como regra inicial:
- Um usuário só poderá consultar e alterar seus próprios itens pessoais.
- Um usuário só poderá consultar e alterar suas próprias coleções privadas.
- Memórias e recomendações da IA deverão ser privadas por usuário.
- Logs de ações da IA deverão ser acessíveis apenas ao proprietário e aos papéis autorizados, conforme política definida.
- Preferências e configurações individuais deverão ser privadas.
- Arquivos deverão respeitar as permissões do registro ao qual pertencem.

### 14.2. Dados públicos

Dados públicos deverão ser publicados por regras explícitas. A visibilidade pública de um perfil não deverá tornar automaticamente públicos todos os itens, coleções, memórias ou atividades do usuário.

### 14.3. Administração

- Não confiar em valores de papel enviados pelo frontend.
- Não permitir que usuários comuns alterem o próprio papel.
- Operações administrativas deverão ser autorizadas no servidor.
- Chaves privilegiadas do Supabase não deverão ser expostas ao cliente.
- Políticas RLS deverão ser testadas inclusive contra acesso direto à API.

### 14.4. Storage

Buckets e caminhos de armazenamento deverão ser definidos por tipo de arquivo. Imagens privadas deverão ter políticas que impeçam acesso por usuários não autorizados. URLs públicas só deverão ser utilizadas para conteúdo explicitamente público.

**Atenção:** RLS não substitui validação de regras de negócio no PHP, e validação no PHP não substitui RLS. Os dois controles deverão ser coerentes.

## 15. Índices, restrições e integridade

Índices deverão ser definidos a partir das consultas reais, mas algumas necessidades previsíveis incluem:
- Índices em colunas de chave estrangeira usadas em junções.
- Índices em `user_id` nas tabelas com dados do usuário.
- Índice único para `profiles.username`, caso seja único.
- Índice único para código de módulo e slug de categoria, conforme escopo.
- Índice único composto para evitar duplicidade em relações associativas.
- Índice único para identificadores externos por serviço.
- Índices de busca para títulos e descrições somente após escolher a estratégia de pesquisa.

Restrições candidatas:
- `NOT NULL` em proprietários e campos obrigatórios.
- `CHECK` para valores permitidos de status e visibilidade.
- `UNIQUE` para identificadores que não podem se repetir.
- `FOREIGN KEY` com regras de exclusão cuidadosamente definidas.
- Impedir relacionamentos entre usuários diferentes quando a relação for privada.

Não utilizar `ON DELETE CASCADE` indiscriminadamente. Exclusão de conta, itens, coleções, arquivos, logs e referências externas precisa de política própria.

## 16. Exclusão, retenção e ciclo de vida dos dados

Ainda não há decisão final sobre retenção e exclusão. A especificação deverá definir:
- O que ocorre quando o usuário exclui um item.
- O que ocorre quando exclui uma coleção que contém itens.
- Como arquivos associados são removidos.
- Como a exclusão de conta afeta dados pessoais, memórias, conexões e conteúdo compartilhado.
- Quais registros precisam ser mantidos por obrigação legal ou segurança.
- Como tratar dados que já foram compartilhados publicamente.
- Como revogar conexões com serviços externos.
- Como cumprir solicitações de exportação e exclusão aplicáveis.

A exclusão lógica (`deleted_at`) poderá ser considerada em entidades específicas, mas não deverá ser aplicada automaticamente a todas as tabelas.

## 17. Decisões pendentes antes da implementação

1. Aprovar o conjunto inicial de tabelas e separar o que pertence à primeira versão do que pode esperar.
2. Definir os campos definitivos do perfil e as regras de username.
3. Definir os papéis e o mecanismo confiável de autorização administrativa.
4. Definir a lista oficial de módulos, categorias e seus códigos.
5. Definir se o catálogo e os itens pessoais serão entidades separadas como proposto.
6. Definir se coleções poderão conter referências do catálogo diretamente ou somente itens salvos pelo usuário.
7. Definir os tipos e atributos específicos de cada item.
8. Definir a política de visibilidade e compartilhamento.
9. Definir quais recursos sociais realmente existirão.
10. Definir o escopo de sincronização e dados permitidos do Spotify.
11. Definir como tokens de integrações serão armazenados e revogados.
12. Definir a estrutura, limites, retenção e controles da memória da IA.
13. Definir quais dados a IA poderá consultar e quais ações poderá executar.
14. Definir a política de exclusão, retenção, exportação e backups.
15. Definir buckets, limites e regras de arquivos.
16. Definir as políticas RLS tabela por tabela.
17. Definir consultas prioritárias para orientar índices e pesquisa.
18. Validar requisitos de LGPD e demais obrigações aplicáveis.

## 18. Relação com os demais documentos

Este arquivo deverá permanecer separado do `SDD.md`.

| Documento | Responsabilidade |
|---|---|
| `SDD.md` | Define o comportamento esperado do produto e seus requisitos. |
| `BD.md` | Define como os dados serão estruturados e relacionados no banco. |
| `ARQUITETURA.md` | Define componentes, responsabilidades e comunicação. |
| `SEGURANCA.md` | Detalha ameaças, controles, autenticação, autorização e privacidade. |
| `IA.md` | Detalha memória, recomendações, permissões e integração com provedores. |

Se um requisito do SDD mudar e afetar o banco, este documento deverá ser atualizado. Se uma limitação do banco afetar um requisito, a decisão deverá ser discutida e registrada nos documentos correspondentes.

## 19. Orientações para agentes e desenvolvedores

Quem utilizar este documento deverá:
- Ler o `SDD.md` e este arquivo antes de propor migrations.
- Não criar tabelas apenas porque aparecem como candidatas.
- Não considerar colunas e tipos sugeridos como definitivos.
- Identificar relações sem integridade referencial convencional.
- Descrever as políticas RLS e testar acesso entre usuários distintos.
- Não expor chaves privilegiadas, senhas ou tokens.
- Não duplicar credenciais gerenciadas pelo Supabase Auth.
- Evitar colunas JSONB para dados que precisem de integridade, filtros ou relacionamentos próprios.
- Não aplicar exclusão em cascata sem analisar os efeitos.
- Criar migrations versionadas e revisáveis somente após aprovação.
- Manter este documento sincronizado com o esquema realmente implementado.

Quando uma regra de negócio não estiver definida, registrar a dúvida e solicitar decisão. Não preencher lacunas com suposições silenciosas.

---

## 20. Estado atual

Este documento é um **modelo conceitual inicial**, criado para orientar a próxima etapa de levantamento e modelagem.

Ele ainda não contém:
- SQL definitivo.
- Migrations.
- Políticas RLS executáveis.
- Triggers ou funções de produção.
- Tipos e restrições finais.
- Aprovação de todas as tabelas candidatas.

A próxima etapa deverá revisar as entidades, relacionamentos e permissões, começando pelos dados pessoais, módulos, itens, coleções e autenticação. Somente depois da validação deverá ser produzido o esquema físico do Supabase.


---

## 21. Atualização do modelo conceitual após a primeira rodada funcional

Esta seção complementa as entidades candidatas anteriores para refletir as funcionalidades aprovadas no SDD, versão 0.3. As tabelas e colunas descritas continuam conceituais. Não constituem SQL aprovado nem autorização para criar migrations.

### 21.1. Itens e estados do My Closet

A entidade `user_items` deverá suportar, para o My Closet, pelo menos os estados:
- `owned`: item que o usuário possui.
- `wanted`: item que deseja adquirir.
- `reference`: referência sem declaração de posse ou intenção de compra, se aplicável.

A lista final de valores deverá ser validada e restringida no banco. Looks (`outfits`) e seus itens associados deverão aceitar tanto itens `owned` quanto `wanted`. A regra deverá ser validada no servidor, não apenas na interface.

### 21.2. Looks e ocasiões

A entidade `outfits` deverá contemplar:
- Criação manual ou por IA.
- Itens próprios e desejados na mesma combinação.
- Ocasião associada, quando informada (por exemplo, escola, festa, passeio ou trabalho).
- Metadados suficientes para registrar a origem da sugestão e permitir histórico ou reversão quando aplicável.

Campos candidatos adicionais:
- `occasion_code` — TEXT nullable, validado contra catálogo de ocasiões.
- `ai_recommendation_id` — UUID nullable, se houver referência persistida à recomendação.
- `updated_at` — TIMESTAMPTZ.

### 21.3. My Music e conteúdos externos

O modelo de referências externas deverá suportar tipos como música, artista, álbum, podcast e playlist, sem presumir que a API do Spotify disponibilize todas as operações para todos os tipos.

A tabela `user_external_content` deverá permitir organização por coleções e categorias. Se playlists forem criadas dentro do YourSpace, diferenciar playlist interna de referência a playlist externa.

### 21.4. My Room e composição visual

Será necessário modelar a composição do ambiente, além de apenas salvar referências. Entidades candidatas:
- `room_layouts`: layouts ou versões salvas de um ambiente do usuário.
- `room_elements`: elementos posicionados em um layout, com referência a mídia, item pessoal ou conteúdo externo.
- `room_themes`: catálogo de temas disponíveis, incluindo temas predefinidos e opções personalizadas.

Atributos de posição, dimensão, camada e estilo deverão ser validados e limitados. Não confiar em coordenadas ou valores de estilo arbitrários enviados pelo cliente. A estratégia de versionamento e renderização permanece pendente.

### 21.5. Explore e salvamento entre módulos

O fluxo de salvar conteúdos do Explore em My Closet, My Music, My Room ou Collections deverá manter a origem do conteúdo e sua referência externa quando aplicável.

A modelagem deverá evitar duplicação desnecessária de metadados. Avaliar uma relação entre item pessoal e entrada de catálogo/referência externa, com validação de propriedade e permissões. Coleções deverão poder reunir tipos distintos de conteúdo; a solução atual `collection_items` precisa ser revista caso só aceite `user_items`.

### 21.6. Education e acompanhamento de progresso

Entidades candidatas adicionais:
- `learning_resources`: cursos, materiais, fontes e referências educacionais curadas.
- `user_learning_resources`: recursos salvos por usuário, com estado e progresso.
- `learning_subjects` ou taxonomia equivalente: matérias e assuntos.
- `learning_progress_events`: eventos de progresso, se o histórico detalhado for necessário.

O progresso deverá distinguir dados informados pelo usuário de dados sincronizados com plataformas externas. Não presumir sincronização automática com provedores de cursos.

### 21.7. Business e projetos

Entidades candidatas adicionais:
- `business_projects`: projetos ou ideias de negócio de propriedade do usuário.
- `business_project_stages`: etapas e estado de andamento.
- `business_resources`: ferramentas, cursos, referências e materiais profissionais salvos.

A autorização deverá garantir isolamento por proprietário. Compartilhamento de projetos não foi aprovado nesta rodada e não deverá ser presumido.

### 21.8. Social: feed, perfis e compartilhamentos

Além de `follows` e `content_shares`, avaliar:
- Campos de visibilidade e estado do perfil em `profiles`.
- `feed_entries` ou uma estratégia de consulta derivada para publicações/coleções compartilhadas por usuários seguidos.
- `follow_requests`, caso perfis privados exijam aprovação antes de estabelecer seguimento.
- `reports` para denúncias e estado de moderação.

O feed deverá conter somente conteúdos efetivamente compartilhados e visíveis ao usuário solicitante. Não duplicar conteúdo privado em tabelas de feed sem manter autorização e sincronização de visibilidade. Comentários, curtidas e mensagens não foram aprovados e não devem ser adicionados por suposição.

### 21.9. Notificações

Entidade candidata:
- `notifications`: destinatário, tipo, origem, referência opcional, estado de leitura, data de criação e metadados mínimos.

Preferências:
- `notification_preferences`: preferências por usuário e tipo de notificação, com opção de ativação/desativação.

Tipos previstos incluem recomendações da IA, novos seguidores, interações sociais aprovadas, atualizações de cursos, atividades de coleções e comunicados da plataforma. Definir canais (in-app, e-mail ou push) separadamente; não presumir canais não aprovados.

### 21.10. Pesquisa global

A pesquisa global deverá consultar os módulos e conteúdos permitidos ao usuário. A arquitetura de pesquisa (PostgreSQL full-text, índices trigram, serviço externo ou combinação) ainda deverá ser escolhida após avaliação de volume, idioma, filtros e desempenho.

Resultados de pesquisa nunca deverão contornar RLS, visibilidade de perfil, permissões de compartilhamento ou controles de módulo.

### 21.11. Permissões e memória da IA

Além de `ai_memories`, avaliar:
- `ai_access_preferences`: permissões do usuário por módulo e categoria de dado.
- `ai_memory_controls` ou campos equivalentes: estado, preferências e políticas de retenção da memória.
- Relação explícita entre uma memória e sua origem, quando necessário para consulta, correção e exclusão.

As permissões deverão ser verificadas no servidor a cada operação. A IA não poderá receber dados apenas porque existe uma memória ou relação no banco. A autorização do usuário não substitui a autorização do proprietário do conteúdo compartilhado.

### 21.12. Histórico e reversão de ações da IA

A tabela `ai_action_logs` deverá registrar, além do estado e confirmação:
- Ação solicitada e ação efetivamente executada.
- Módulo e alvo da operação.
- Data/hora de solicitação, confirmação e execução.
- Resultado e eventual falha.
- Identificador de operação reversa ou referência ao estado anterior, quando tecnicamente possível.

Não armazenar prompts completos, segredos ou conteúdo privado excessivo. A reversão deverá ser implementada por operações compensatórias controladas no servidor; não presumir que toda ação possa ser desfeita.

### 21.13. Administração, relatórios e auditoria

Entidades candidatas:
- `admin_reports` ou geração sob demanda, conforme necessidade.
- `platform_metrics_daily` para métricas agregadas, caso retenção histórica seja necessária.
- `moderation_reports` ou `reports` para denúncias sociais.
- `audit_events` para ações administrativas e eventos de segurança.

Métricas deverão ser agregadas sempre que possível. A modelagem não deverá oferecer ao administrador acesso irrestrito ao conteúdo privado dos usuários apenas para gerar estatísticas.

### 21.14. Status público e incidentes

Entidades candidatas:
- `platform_services`: catálogo dos serviços monitorados, internos e externos.
- `service_incidents`: incidentes, severidade, estado, início, resolução e descrição pública.
- `status_updates`: comunicados e atualizações associados a incidentes ou manutenção.

A leitura da página de status será pública e sem autenticação. Escrita e atualização deverão ser restritas a administradores autorizados. O modelo deverá distinguir indisponibilidade confirmada de estado desconhecido ou não monitorado.

### 21.15. Segurança de conta, sessões e 2FA

A autenticação principal continuará sob responsabilidade do Supabase Auth, sujeito à validação dos recursos efetivamente disponíveis na configuração escolhida.

Não duplicar senhas, segredos TOTP ou códigos de recuperação em tabelas comuns. Para sessões e dispositivos, avaliar os recursos nativos do provedor de autenticação e armazenar apenas metadados necessários, se a aplicação precisar de uma visão complementar. O desenho final de 2FA, revogação e sessões deverá ser validado antes da implementação.

### 21.16. Exportação, exclusão e backups

Entidade candidata:
- `data_export_requests`: solicitação, estado, datas, formato e referência protegida ao arquivo gerado.
- `account_deletion_requests`: solicitação, estado, confirmação, processamento e resultado.

Arquivos exportados deverão ter acesso temporário e restrito, expiração e registro mínimo de auditoria. Backups da plataforma deverão seguir política operacional separada, com controles de acesso, retenção e testes de restauração. Não expor backups administrativos como mecanismo de exportação do usuário.

### 21.17. Preferências, aparência e internacionalização

A tabela `user_preferences` deverá suportar preferências de aparência, idioma, notificações, privacidade e comportamento da IA, evitando concentrar segredos ou dados estruturados críticos em JSONB sem validação.

O idioma inicial será pt-BR. A estrutura poderá armazenar preferência de idioma por usuário, mas traduções adicionais não são necessárias na primeira entrega.

### 21.18. Requisitos transversais do modelo

- Todas as entidades de propriedade pessoal deverão possuir relação inequívoca com o usuário proprietário.
- RLS deverá ser projetado e testado para leitura, inserção, atualização e exclusão.
- Dados públicos deverão ser explicitamente publicados; nunca inferir publicidade a partir da existência de um perfil público.
- Operações administrativas e ações da IA deverão ser autorizadas no servidor.
- Índices de pesquisa não poderão revelar conteúdo não autorizado.
- Tokens e segredos de integrações deverão permanecer em armazenamento seguro fora de tabelas públicas.
- Dados agregados de relatórios deverão reduzir possibilidade de identificação individual.
- Exclusões deverão considerar arquivos, relações, compartilhamentos, logs e obrigações de retenção.

## 22. Alinhamento e pendências

O modelo conceitual foi ampliado para refletir os requisitos funcionais consolidados no SDD versão 0.3. Antes de SQL ou migrations, ainda será necessário:
1. Revisar entidades existentes e novas, eliminando duplicidades.
2. Definir cardinalidades, chaves, restrições e tipos finais.
3. Definir estratégia de referências polimórficas ou alternativas normalizadas.
4. Definir o catálogo oficial de módulos, categorias, tipos e estados.
5. Desenhar RLS tabela por tabela e testar cenários entre usuários.
6. Definir armazenamento, limites e políticas de arquivos.
7. Definir ciclo de vida, retenção, exportação, exclusão e backup.
8. Definir índices e estratégia de pesquisa.
9. Validar recursos reais do Supabase Auth e APIs externas.
10. Aprovar o esquema físico antes de gerar migrations.

## 23. Estado atualizado

Este documento continua sendo um **modelo conceitual**. A atualização registra entidades e relações que serão necessárias para atender ao escopo aprovado, mas não significa que todas as tabelas estejam aprovadas para criação. Não contém SQL executável, migrations ou políticas RLS finais.
