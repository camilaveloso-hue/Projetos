# Nova árvore do site da Aldeia Literária e estudo de marca (curso gravado + curso de 18 meses)

Data: 09/12/2026. Nada foi alterado no site no ar. Este documento é proposta + estudo.
Wireframe visual (abra no navegador): `preview/arquitetura-wireframe.html`.

---

## 1. Resumo (leia só isto se estiver sem tempo)

1. **Marca:** não crie uma segunda marca. Use a Aldeia Literária como guarda-chuva e dê ao curso gravado um **nome de produto descritivo** (ex.: "Primeiros Passos na Escrita Criativa"), sempre escrito como "da Aldeia Literária". Motivos no item 4.
2. **Site:** a Aldeia vira **a escola** (home = porta de entrada) e cada oferta é uma **página de produto** com URL própria. O que organiza tudo para o visitante é uma **trilha em 2 degraus visíveis**: *Comece* (curso gravado) → *Desenvolva* (curso de 18 meses ao vivo), com espaço marcado para degraus futuros.
3. **Como não confundir:** o curso gravado **não** é "a Aldeia Literária"; é um curso da Aldeia. Isso se resolve com uma **tabela "o que está incluído" lado a lado** (certificado Anhanguera, feedback individual, aula ao vivo e comunidade só no curso de 18 meses) e com nomes distintos. Não precisa de marca nova para isso.
4. **Calendário:** as matrículas abrem em janeiro de 2027. Recomendo **dois tempos**: agora, só acrescentar (menu "Cursos", faixa na home e a página do gravado, já no endereço final); depois da matrícula, migrar a home para "escola" (item 3).

---

## 2. Onde o site está hoje

Pelo repositório (`wordpress/entrega`, home v30):

```
Home (= página de vendas do curso de 18 meses, lista de espera)
 ├─ Menu: Quem conduz · Jornada · Dúvidas · Sobre · Blog   [CTA único: Entrar na lista de espera]
 ├─ /novo-sobre/                       Sobre
 ├─ /sobre-a-fundadora/                Camila
 ├─ /professores-laura-marques/  /professores-lucas-oliveira/  /professora-lavinia/   (Ana: ainda sem página)
 ├─ /como-escolher-curso-de-escrita-criativa/   Guia
 ├─ /imprensa/   /blog/   /politica-de-cancelamento-e-reembolso/
 └─ Tally 0QNWPy (lista de espera)
```

**O problema de estrutura:** a home e o curso são a mesma coisa. O menu inteiro (Jornada, Dúvidas, Quem conduz) é âncora dentro da página de vendas de **um** produto. Qualquer segundo produto não tem onde morar sem brigar com o primeiro. Há também um único CTA (lista de espera), que não serve para um curso gravado que se compra na hora.

**Ponto a favor:** o H1 aprovado já é "Aldeia Literária: Escola para escritores iniciantes". Ou seja, o posicionamento de **escola** já existe; falta a estrutura acompanhar.

---

## 3. Como escolas com várias ofertas organizam o site (o que vi nas páginas)

Li as home de quatro operações. Limites: a Gotham Writers (escola de escrita) bloqueou a leitura automática (403), e não encontrei uma escola brasileira de escrita com essa combinação organizada na mesma home; os resultados foram cursos avulsos na Hotmart e iniciativas isoladas. Os preços da Alura não carregaram. Leitura de menus feita por extração automática de texto: vale conferir no navegador.

| Escola | Menu superior | Como separa as ofertas | Marca |
|---|---|---|---|
| [Alura](https://www.alura.com.br/) | Home · Cursos · Aulas ao vivo · Empregabilidade · IA · Conteúdos · Para Empresas · botão "Ver planos" | Dentro de "Cursos" o visitante escolhe **por três portas**: Área de interesse, Carreiras (trilhas) e **Senioridade (Iniciante / Intermediário / Avançado)**. Conteúdo gratuito em "Conteúdos". Cada menu termina em "Escolha seu plano". | Uma marca forte (Alura) + sub-produtos com nome próprio (Alura Língua, Casa do Código, Talent Lab) + grupo controlador listado só no rodapé |
| [Rocketseat](https://www.rocketseat.com.br/) | Aprender · Soluções · Faculdade · Entrar | Bloco "Para onde você quer ir?" com **4 cartões** (Plataforma, Faculdade, Para Empresas, Para Escolas). O FAQ tem "Qual é a diferença entre as soluções?" e "Como escolher?". | Guarda-chuva com **nomes de produto** (Rocketseat One, Faculdade de Tecnologia Rocketseat) |
| [Casa do Saber](https://casadosaber.com.br/) | Cursos · Professores · +Psicanálise · pós-graduação · Entrar | Streaming de cursos curtos por assinatura (Casa do Saber+) e, **à parte**, programas longos: pós-graduação em subdomínio próprio e +Psicanálise, que não entra na assinatura. Catálogo em trilhas temáticas ("Estimule sua criatividade"). | Marca-mãe + sub-marcas |
| [Jerry Jenkins (escrita, EUA)](https://jerryjenkins.com/writing-courses/) | Página de cursos | Escada: **mini curso grátis de 5 dias** → cursos avulsos (ex.: Novel Blueprint) → Guild por assinatura (mensal ou anual, com coaching). Preços divergiam entre as páginas; confirme antes de citar. | Uma marca só, o nome do autor |

### Padrões que se repetem (e servem para você)

1. **A home é a escola, não o produto.** Produto tem página própria. Em nenhuma das quatro a home é a venda de um curso só.
2. **O visitante escolhe pela situação dele, não pelo nome do produto:** nível (Alura), objetivo ("Para onde você quer ir?", Rocketseat), tema (Casa do Saber). Nenhuma usa quiz; usam cartões e filtros.
3. **A oferta longa/cara fica claramente separada da curta/barata**, com nome e página próprios (Faculdade, pós-graduação, +Psicanálise). É exatamente o seu caso: gravado barato × curso de 18 meses com certificado.
4. **Todas têm uma página/FAQ do tipo "qual escolher?"** Você já tem a base: o Guia `/como-escolher-curso-de-escrita-criativa/`.
5. **Ninguém criou um segundo site para o produto de entrada**; usaram nomes de produto sob a marca-mãe (Rocketseat One, Casa do Saber+).

---

## 4. Estudo: marca nova ou guarda-chuva?

### As três opções

- **A. Guarda-chuva (uma marca, vários produtos):** tudo é "da Aldeia Literária"; os produtos têm nome descritivo.
- **B. Marca separada:** outro nome, outro Instagram, outro site, sem ligação visível.
- **C. Marca endossada:** nome próprio + "da Aldeia Literária" (meio-termo; um dos materiais que li alerta que fica caro quando a empresa é pequena, porque cada marca precisa de produto, comunicação e vendas próprios).

### Comparação (julgamento meu, com base nos conceitos de [arquitetura de marca](https://www.shopify.com/blog/brand-architecture) e no que você já tem)

| Critério | A. Guarda-chuva | B. Marca separada | C. Endossada |
|---|---|---|---|
| Confiança emprestada (+400 alunos, imprensa, Anhanguera) | Alta: o produto barato nasce com ela | Zero: começa do zero | Média-alta |
| Custo e esforço (site, redes, e-mail, domínio, SEO) | Baixo | **Alto**: dobra o trabalho de uma equipe pequena | Médio |
| Autoridade no Google | Concentra tudo em `aaldeialiteraria.com.br` | Divide a autoridade | Concentra em parte |
| Risco de "baratear" a imagem da Aldeia | Existe, mas controlável com nome de produto e tabela comparativa | Nenhum | Baixo |
| Risco reputacional (reclamação no curso barato respinga na Aldeia) | **Existe** | Nenhum | Existe, menor |
| Clareza para o visitante | Alta, se a trilha for visível | Média: "são a mesma gente?" | Média |
| Escalar para um 3º, 4º produto | **Muito alta** (é o que o guarda-chuva faz) | Cada produto novo = marca nova | Média |

### Quando a marca separada valeria a pena (e por que não é o seu caso)

| Condição que justificaria marca nova | Sua situação |
|---|---|
| Público diferente do da escola | **Igual:** escritor iniciante. É o degrau de baixo da mesma escada. |
| Produto que contradiz a imagem/qualidade da escola | Aulas suas, na metodologia da Aldeia. O incômodo que você descreve ("são aulas antigas") é de **consistência**, e se resolve com rótulo honesto e, se quiser, uma introdução gravada nova, não com outra marca. |
| Risco de reputação alto | Baixo, desde que a página não prometa o que o gravado não entrega (item 5.3). |
| Intenção de vender/separar o negócio | Não mencionou. |
| Marca principal posicionada como premium/exclusiva | Preço e posicionamento são acessíveis ("escola para escritores iniciantes"). Não há luxo a proteger. |

### Recomendação

**Opção A, com uma regra de nome:**

- O curso gravado ganha **nome descritivo próprio**, que diz o que é: ex. **"Primeiros Passos na Escrita Criativa"** (sugestão; o nome é decisão sua).
- Sempre escrito como **"[nome] · da Aldeia Literária"**. Nada de "Aldeia Lite", "Aldeia Básico" ou "Aldeia Express": nome com cara de versão menor puxa o preço do curso principal para baixo.
- O curso de 18 meses mantém o nome atual: **Escrita Criativa: Desenvolvimento e Prática**.
- Cada produto tem **uma frase de papel** na trilha: o gravado é "para começar no seu ritmo", o de 18 meses é "para ser acompanhado até o livro".

**Por que não a separada:** você ganharia clareza que dá para obter de graça com a tabela comparativa, e pagaria com dobro de trabalho, divisão de autoridade e perda de confiança herdada. Para quem quer **escalar para mais produtos**, marca nova por produto é o caminho que mais cresce em custo.

**Quando eu mudaria de ideia:** se o curso gravado for vendido para um público que não é o da escola (ex.: escrita terapêutica, adolescentes), ou se começar a render reclamações e reembolsos que você não quer associar à Aldeia. Teste barato antes de fechar o nome: pergunte a 10 pessoas da comunidade/lista, em enquete de stories, "qual destes nomes você entende melhor?", mostrando 2 ou 3 opções.

> O que este estudo **não** tem: dados de mercado do seu público, nem preço/vendas do curso gravado. É uma recomendação de estratégia, não uma previsão.

---

## 5. A nova árvore do site

### 5.1 A trilha (o que organiza tudo)

```
COMECE                              DESENVOLVA                          (PUBLIQUE e outros: futuros)
Curso gravado                       Escrita Criativa:                   espaço reservado na página
"Primeiros Passos…"                 Desenvolvimento e Prática           de cursos; só aparece
compra imediata, no seu ritmo       18 meses, ao vivo toda quarta,      quando existir produto
                                    feedback individual, comunidade,
                                    certificado Anhanguera
```

Candidatos naturais a degraus futuros (a decidir por você): oficinas curtas por gênero, leitura crítica/mentoria individual, aulões (o Aulão Universal já funciona como porta de entrada, pois dá desconto na matrícula), clube de escrita por assinatura.

### 5.2 Árvore proposta

```
aaldeialiteraria.com.br
├─ /                                 HOME = a escola (Fase 2; ver 5.4)
│    hero: "Escola para escritores iniciantes"
│    "Por onde começar?": 2 cartões (Comece · Desenvolva) + link "Não sei qual escolher"
│    professores · fundadora · depoimentos · blog recente · lista de e-mails
├─ /cursos/                          CATÁLOGO + trilha, com tabela comparativa
│   ├─ /cursos/primeiros-passos/                    (nome provisório) curso gravado → checkout
│   └─ /cursos/escrita-criativa-desenvolvimento-e-pratica/    curso de 18 meses → lista de espera/matrícula
│        └─ (a página de vendas atual da home vai para cá, na Fase 2)
├─ /por-onde-comecar/                guia de decisão (reaproveita o Guia atual)
├─ /professores/                     lista dos professores (hoje inexistente)
│   ├─ /sobre-a-fundadora/  /professores-laura-marques/  /professores-lucas-oliveira/  /professora-lavinia/  (+ Ana)
├─ /sobre/                           (hoje /novo-sobre/)
├─ /blog/                            artigos, com chamada para a trilha no fim de cada post
├─ /imprensa/   /politica-de-cancelamento-e-reembolso/   (rodapé)
└─ (rodapé) Instagram · TikTok · Amazon (livros) · CNPJ
```

### 5.3 Menu sugerido

`Cursos ▾ (Comece: curso gravado · Desenvolva: curso de 18 meses · Ver trilha completa)` · `Por onde começar` · `Professores` · `Blog` · `Sobre` · **[botão: Ver cursos]**

- O botão do topo muda de "Entrar na lista de espera" (que só serve a um produto) para "Ver cursos". Dentro de cada produto, o CTA próprio: *Comprar agora* (gravado) e *Entrar na lista de espera* (18 meses).

### 5.4 Duas fases (por causa de janeiro)

| | O que muda | Risco |
|---|---|---|
| **Fase 1 (agora até a abertura de matrículas)** | Home continua vendendo o curso de 18 meses. Acrescenta: item de menu "Cursos", faixa na home "Está começando? Conheça o curso gravado" e as duas páginas novas já nos **endereços finais** (`/cursos/...`). | Baixo. Não mexe na página que já está com SEO/FAQ/Schema recém-ajustados e em campanha. |
| **Fase 2 (depois que a matrícula fechar)** | A venda do 18 meses sai da home para `/cursos/escrita-criativa-desenvolvimento-e-pratica/`, com **redirecionamento 301** da âncora/versão antiga e o schema `Course` movido junto. A home vira "a escola". | Médio: a home hoje concentra o ranking para "curso de escrita criativa para iniciantes"; mover exige conferir canonical, título SEO e Search Console. |

Fazer a Fase 2 com a matrícula aberta arrisca perder conversão no momento mais caro do ano; por isso a separação.

### 5.5 O que a página do curso gravado precisa ter (para não gerar frustração nem reembolso)

1. **Tabela lado a lado** com o curso de 18 meses: aula ao vivo, feedback individual, comunidade, certificado de extensão (Anhanguera), prazo de acesso, preço. Sem "sim" falso: se o gravado não tem, escreva "não inclui".
2. **Dizer o que é:** aulas gravadas da Camila Veloso, com a metodologia da Aldeia, para quem quer começar sem compromisso. Se são aulas antigas, diga "gravadas em [ano]" em vez de esconder; transparência protege a Aldeia mais do que uma marca nova.
3. **Não usar o certificado Anhanguera, "MEC" nem "extensão universitária"** nessa página, a menos que o gravado também seja. Hoje esses termos são do curso de 18 meses e o site já os trata com cuidado.
4. **Ponte para cima:** "Gostou? Continue no curso de 18 meses" com, se você quiser, **abatimento na matrícula** de quem comprou o gravado (hoje já existe esse mecanismo para quem comprou o Aulão Universal, e a matrícula é de R$ 105).
5. **Schema `Course` + `Offer`** próprio, preço correto e política de reembolso (Código de Defesa do Consumidor: 7 dias para compra on-line; a página atual de cancelamento é do curso de 18 meses e precisa de versão para o gravado).

### 5.6 O que reaproveitar do que já existe

| Já existe | Uso na nova árvore |
|---|---|
| Guia `/como-escolher-curso-de-escrita-criativa/` | Vira `/por-onde-comecar/` (ou continua com o mesmo endereço e ganha o novo rótulo no menu; mudar o endereço exige 301) |
| Página de professores individuais | Sem mudança; falta só a lista `/professores/` |
| Blog | Cada post fecha com cartão "Comece" ou "Desenvolva", conforme o assunto (ex.: "curso vale a pena?" → comparativo) |
| FAQ/JSON-LD da home | Vai junto para a página do curso de 18 meses na Fase 2 |
| Tally `0QNWPy` (lista de espera) | Fica no 18 meses. Crie um segundo formulário/tag para quem pede informações do gravado, para segmentar o e-mail |

---

## 6. Decisões que dependem de você

1. **Nome do curso gravado** (sugestão: "Primeiros Passos na Escrita Criativa"). Pode testar 2 ou 3 em enquete.
2. **Preço e plataforma de venda** do gravado (checkout, prazo de acesso, nota fiscal). Não defini preço.
3. **O gravado dará abatimento na matrícula do 18 meses?** Recomendo que sim: transforma o produto barato em degrau.
4. **Quantas aulas, duração e se terá algum certificado simples** (da Aldeia, sem relação com a Anhanguera).
5. **Fase 1 antes de janeiro?** Se sim, o próximo passo é eu montar as duas páginas novas + menu + faixa, no mesmo padrão dos modelos Elementor atuais (Plano B de HTML colável incluído).
6. **Rótulo da trilha:** "Comece / Desenvolva" é proposta; pode ser outra palavra (Iniciante / Jornada completa), desde que seja a **situação do aluno**, como Alura e Rocketseat fazem, e não o nome do produto.

---

## Fontes

- [Alura](https://www.alura.com.br/) · [Rocketseat](https://www.rocketseat.com.br/) · [Casa do Saber](https://casadosaber.com.br/) (home lidas em 09/12/2026)
- [Jerry Jenkins, cursos de escrita](https://jerryjenkins.com/writing-courses/) (resultado de busca, não li a página completa; preços divergentes)
- [Shopify, arquitetura de marca](https://www.shopify.com/blog/brand-architecture) · [Qualtrics, guia de arquitetura de marca](https://www.qualtrics.com/en-gb/articles/strategy-research/brand-architecture/) (conceitos de guarda-chuva, casa de marcas e marca endossada)
- Repositório: `wordpress/entrega/home-v30*`, `entregas/01-dados-e-dominios.md`
