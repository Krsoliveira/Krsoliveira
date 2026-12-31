<div align="center">

<img src="./assets/banner-perfil.png" alt="Ilustração em estilo blueprint técnico integrando engenharia civil e BIM, software, PCP e controle interno" width="100%" />

# KAIQUE RAFAEL

**Automação, Software & Engenharia · C#, Java, Python e TypeScript · Autodesk/BIM · Controle Interno · Cloud & Segurança**

Analista de Controle Interno e desenvolvedor que usa engenharia de software, automação e dados para transformar processos técnicos e operacionais em soluções rastreáveis e auditáveis.

![Aberto a oportunidades](https://img.shields.io/badge/ABERTO_A_OPORTUNIDADES-161B22?style=for-the-badge&logoColor=white)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaique-rafael-oliveira/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-161B22?style=for-the-badge)](https://krsoliveira.com.br/)
[![E-mail](https://img.shields.io/badge/E--mail-161B22?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kaiquerafael118@gmail.com)

</div>

---

## Sobre

Desenvolvo sistemas, APIs e automações com **C#/.NET, Java, Python e TypeScript**, unindo engenharia de software, **automação de softwares Autodesk, com foco atual em Revit/BIM** e práticas de **cloud e segurança**. Minha atuação como **Analista de Controle Interno** traz uma visão prática de **controle, rastreabilidade e qualidade de dados**, que levo para cada solução que construo.

**Estou aberto a oportunidades** em engenharia de software (backend ou full stack), automação em engenharia e Autodesk/BIM e soluções orientadas a dados e controle interno.

<table width="100%">
  <tr>
    <td width="22%"><b>Backend &amp; Automação</b></td>
    <td width="78%">C# (.NET) · Java (Spring Boot) · Python (FastAPI, Django, Flask) · TypeScript (Node.js)</td>
  </tr>
  <tr>
    <td><b>Engenharia &amp; Autodesk</b></td>
    <td>Autodesk Revit API · pyRevit · Motor de cálculo em Python</td>
  </tr>
  <tr>
    <td><b>Frontend &amp; Dados</b></td>
    <td>React · Next.js · TypeScript · PostgreSQL · SQL Server · Pandas · Power BI</td>
  </tr>
  <tr>
    <td><b>Cloud &amp; Segurança</b></td>
    <td>Docker · Railway · Google Cloud · Terraform · GitHub Actions (DevSecOps) · Auth &amp; RLS</td>
  </tr>
</table>

> Em projetos existentes, a stack do projeto prevalece. Em projetos novos, escolho entre C#, Java, Python e TypeScript conforme o domínio do problema.

---

## Projetos públicos em destaque

<div align="center">
<a href="https://github.com/Krsoliveira/pcp-inteligente-producao">
  <img src="https://raw.githubusercontent.com/Krsoliveira/pcp-inteligente-producao/main/docs/imagens/dashboard-2026-10.png" alt="Dashboard do PCP Inteligente com indicadores de produção" width="760" />
</a>
</div>

### [PCP Inteligente](https://github.com/Krsoliveira/pcp-inteligente-producao)

Plataforma de Planejamento e Controle da Produção com rastreabilidade do recebimento da matéria-prima ao lote do produto acabado.

- **Clean Architecture e DDD**, com domínio em Java puro e regras de negócio nas entidades
- **Listas técnicas (BOM) versionadas**, ordens com máquina de estados e consumo planejado × real com desvio justificado
- **1.600+ testes**, com Testcontainers sobre PostgreSQL real
- **Segurança**: JWT, BCrypt, erros no padrão RFC 9457 e CI com CodeQL, Semgrep, Gitleaks, Trivy e OWASP Dependency-Check; DAST com OWASP ZAP
- **40+ ADRs** registrando o porquê de cada decisão de arquitetura
- **Cloud**: deploy sob demanda no Google Cloud com Terraform e ambiente de staging no Railway

<sub><b>Java 21 · Spring Boot · React · TypeScript · PostgreSQL · Flyway · Docker · GitHub Actions · Terraform · Google Cloud · Railway</b></sub>

### [Engineering-BIM](https://github.com/Krsoliveira/Engineering-BIM)

Add-in em C# para Autodesk Revit 2026 que automatiza tarefas de modelagem, levantamento e exportação em projetos de Engenharia Civil e BIM.

- **11 comandos** na ribbon do Revit, incluindo criação de níveis, plantas, paredes e pisos, levantamento de paredes e exportação em PNG e IFC
- **Arquitetura em camadas**, com regras de domínio independentes da API do Revit
- **493 testes aprovados** localmente em 25/12/2026, incluindo testes de arquitetura
- **ADRs** registrando as decisões de arquitetura e seus limites

<sub><b>C# · .NET · Revit API · Arquitetura em camadas · Testes de arquitetura · ADRs</b></sub>

### [RAG Cloud GCP](https://github.com/Krsoliveira/rag-cloud-gcp)

Plataforma RAG multiusuário com busca híbrida, OCR e chat com citações verificadas sobre documentos próprios.

- **Arquitetura hexagonal** Java 21 (Spring Boot) e PostgreSQL com pgvector (HNSW + busca lexical + RRF)
- **Pipeline GCP** (Cloud Storage, Document AI, Cloud Tasks, Vertex AI e Gemini) com modo local reproduzível
- **Autenticação JWT** com rotação de refresh token, proteção contra BOLA (isolamento por usuário) e rate limiting
- **CI rígido** com Testcontainers, SAST (CodeQL/Semgrep), DAST (OWASP ZAP), Trivy e SBOM CycloneDX

<sub><b>Java 21 · Spring Boot · React · TypeScript · PostgreSQL (pgvector) · Google Cloud (Vertex AI, Document AI, Cloud Tasks)</b></sub>

### [PontoApp — Registro de Ponto](https://github.com/Krsoliveira/Registros_Ponto)

Sistema de controle de ponto eletrônico para equipes, modelado a partir dos requisitos do REP-P (registro de ponto por programa, Portaria MTP 671/2021). O projeto não afirma conformidade legal.

- **Marcações imutáveis** no banco de dados
- **NSR e hash SHA-256 encadeado**: cada marcação recebe um número sequencial e um hash ligado à anterior, permitindo detectar adulterações
- **Correções sem exclusão**: ajustes são registrados sem apagar o histórico
- **Trilha de auditoria imutável** e perfil de auditor somente leitura
- **Mais de 500 testes**, com Testcontainers sobre PostgreSQL real

<sub><b>Java 21 · Spring Boot · PostgreSQL 17 · Railway</b></sub>

### [SGA — Sistema de Gestão de Auditorias](https://github.com/Krsoliveira/SGA_WEB)

Plataforma corporativa para gestão ponta a ponta de auditorias operacionais e Controles Internos.

- **Fluxo hierárquico e revisão item a item** (`ABERTA → RESPONDIDA → SANADA`), com segregação de funções e trilha auditável
- **Execução padronizada e evidências**, com catálogo versionado de atividades, upload validado por assinatura mágica e cálculo de nota no domínio
- **Pendências, recuperações financeiras e planejamento anual** (`T1–T4`) com acompanhamento de reincidências
- **Relatório executivo em PDF** (ReportLab, geração stateless) e CI automatizado

<sub><b>Python · FastAPI · React · TypeScript · PostgreSQL · ReportLab</b></sub>

### [Análise Comercial — Varejo (Power BI)](https://github.com/Krsoliveira/portfolio-analise-comercial)

Relatório de Power BI acompanhando faturamento, margem, curva ABC, lojas, clientes e devoluções de uma rede varejista fictícia (306 lojas em 34 países) — [ver relatório online interativo](https://app.powerbi.com/view?r=eyJrIjoiMGE1YWFmMTMtZTZjYS00NzE1LWIwOWUtMTZiZWI1YWUyOGRiIiwidCI6IjA2NWE1ZTM3LTFkMzUtNGNlZC04MjM0LTdhNjM2YjAxMjdkYiJ9&pageName=capa).

- **Modelo estrela** (2 fatos e 4 dimensões) com agregações implícitas desligadas e métricas em medidas DAX explícitas
- **Curva ABC dinâmica** e comparação YoY ajustada ao mesmo período (`dCalendario[Tem Vendas]`)
- **Seis páginas em tema escuro** com filtros sincronizados, Power Query com fonte única e limites da base documentados

<sub><b>Power BI · DAX · Power Query · Modelagem Estrela</b></sub>

---

## Engenharia & Autodesk (repositórios privados)

<div align="center">
  <img src="./assets/capa-engenharia-bim.png" alt="Ilustração em estilo blueprint técnico de modelagem estrutural BIM e nós paramétricos de automação" width="760" />
</div>

Projetos de automação voltados a engenharia civil e modelagem BIM. Os repositórios permanecem privados enquanto passam por consolidação e documentação — por isso estão descritos sem links.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>revit-casa</h3>
      <p><i>Repositório privado</i></p>
      <p>Extensão pyRevit para Autodesk Revit 2026 que reconstrói, a partir do DWG, a planta de uma casa de um curso de Revit: arquitetura, vistas, cotas e pranchas. Esboços de estrutura, elétrica e hidrossanitária em andamento.</p>
      <sub><b>Python · pyRevit · Revit API</b></sub>
    </td>
    <td width="50%" valign="top">
      <h3>Auxiliar de Engenharia</h3>
      <p><i>Repositório privado</i></p>
      <p>Calculadoras de campo e gestão de obra para engenharia civil, com motor de cálculo em Python puro (unidades validadas com Pint, testes com Hypothesis) e dossiê auditável.</p>
      <sub><b>Python · FastAPI · Pint · Hypothesis · React · TypeScript · PostgreSQL</b></sub>
    </td>
  </tr>
</table>

---

## Software, APIs & Dados (em preparação · repositórios privados)

Projetos pessoais em evolução, sem links enquanto os repositórios forem privados.

- **Gerente de Contas**: painel compartilhado de despesas da casa, com assinaturas, contas recorrentes, parcelamentos e projeção de 12 meses; dados isolados por casa (`household_id`) no banco (Row-Level Security) e autenticação com Better Auth. `Next.js · TypeScript · Better Auth · PostgreSQL (RLS) · Railway`
- **Health Tracker Infantil**: histórico de saúde infantil com verificação de posse dos dados em toda consulta no servidor. `Next.js · TypeScript · Prisma · Zod · PostgreSQL`
- **Laboratórios de arquitetura**: estudos de microsserviços, análise de dados de supply chain e simulação de integração ERP.

---

## Atuação em Controle Interno (projetos corporativos privados)

<div align="center">
  <img src="./assets/capa-controle-interno.png" alt="Ilustração em estilo blueprint técnico de pipeline de dados, trilha de auditoria e escudo de segurança" width="760" />
</div>

Sistemas desenvolvidos no contexto corporativo de Controle Interno. Como os repositórios são privados, descrevo apenas arquitetura e decisões técnicas.

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <h3>Modernização de Sistema de Controle Interno</h3>
      <p>API REST e interface web sobre banco legado SQL Server para dar rastreabilidade e velocidade ao fluxo operacional.</p>
      <ul>
        <li>API REST com Spring Boot 3 e Spring Data JPA</li>
        <li>Autenticação JWT com Spring Security</li>
        <li>Consultas nativas sobre base legada SQL Server</li>
        <li>Interface em React com Vite</li>
      </ul>
      <sub><b>Java 17 · Spring Boot · React · SQL Server</b></sub>
    </td>
    <td width="33%" valign="top">
      <h3>Portal Corporativo de Governança e Indicadores</h3>
      <p>Portal desenvolvido em equipe (+800 commits, fluxo de branches e pull requests) para gestão de indicadores e rotinas internas.</p>
      <ul>
        <li>Migração planejada de Spring Boot e React para Django</li>
        <li>Módulos de indicadores, atas e cronograma</li>
        <li>Controle de acesso e criptografia de campos sensíveis</li>
        <li>Integração com IA generativa e Docker</li>
      </ul>
      <sub><b>Python · Django · Docker · SQL Server</b></sub>
    </td>
    <td width="33%" valign="top">
      <h3>Ferramenta de Análises e ETL</h3>
      <p>Plataforma onde o analista envia extrações, define parâmetros e recebe tabelas e planilhas prontas para validação.</p>
      <ul>
        <li>ETL de relatórios ERP/SAP com regras de negócio</li>
        <li>Pipeline de carga, validação, transformação e exportação</li>
        <li>Contrato OpenAPI e testes por análise</li>
        <li>Interface em React com Vite</li>
      </ul>
      <sub><b>Python · Pandas · React · OpenAPI · SAP</b></sub>
    </td>
  </tr>
</table>

---

## Tecnologias

<table width="100%">
  <tr>
    <td width="20%"><b>Linguagens</b></td>
    <td width="80%">
      <img src="https://img.shields.io/badge/C%23-161B22?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
      <img src="https://img.shields.io/badge/Java-161B22?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
      <img src="https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/JavaScript-161B22?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" />
      <img src="https://img.shields.io/badge/SQL-161B22?style=flat-square" alt="SQL" />
    </td>
  </tr>
  <tr>
    <td><b>Engenharia &amp; Autodesk</b></td>
    <td>
      <img src="https://img.shields.io/badge/.NET-161B22?style=flat-square&logo=dotnet&logoColor=white" alt=".NET" />
      <img src="https://img.shields.io/badge/Revit_API-161B22?style=flat-square&logo=autodesk&logoColor=white" alt="Revit API" />
      <img src="https://img.shields.io/badge/pyRevit-161B22?style=flat-square&logo=python&logoColor=white" alt="pyRevit" />
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Spring_Boot-161B22?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Django-161B22?style=flat-square&logo=django&logoColor=white" alt="Django" />
      <img src="https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
      <img src="https://img.shields.io/badge/JWT-161B22?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
      <img src="https://img.shields.io/badge/Better_Auth-161B22?style=flat-square&logo=betterauth&logoColor=white" alt="Better Auth" />
    </td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=white" alt="React" />
      <img src="https://img.shields.io/badge/Next.js-161B22?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
      <img src="https://img.shields.io/badge/Vite-161B22?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-161B22?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    </td>
  </tr>
  <tr>
    <td><b>Dados e BI</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/SQL_Server-161B22?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
      <img src="https://img.shields.io/badge/Pandas-161B22?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
      <img src="https://img.shields.io/badge/Power_BI-161B22?style=flat-square&logo=powerbi&logoColor=white" alt="Power BI" />
      <img src="https://img.shields.io/badge/SAP-161B22?style=flat-square&logo=sap&logoColor=white" alt="SAP" />
    </td>
  </tr>
  <tr>
    <td><b>Cloud e deploy</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Railway-161B22?style=flat-square&logo=railway&logoColor=white" alt="Railway" />
      <img src="https://img.shields.io/badge/Google_Cloud-161B22?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud" />
      <img src="https://img.shields.io/badge/Terraform-161B22?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
      <img src="https://img.shields.io/badge/Vercel-161B22?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
    </td>
  </tr>
  <tr>
    <td><b>Qualidade</b></td>
    <td>
      <img src="https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=white" alt="Git" />
      <img src="https://img.shields.io/badge/GitHub_Actions-161B22?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/JUnit_5-161B22?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5" />
      <img src="https://img.shields.io/badge/Testcontainers-161B22?style=flat-square&logo=testcontainers&logoColor=white" alt="Testcontainers" />
      <img src="https://img.shields.io/badge/Pytest-161B22?style=flat-square&logo=pytest&logoColor=white" alt="Pytest" />
      <img src="https://img.shields.io/badge/OpenAPI-161B22?style=flat-square&logo=openapiinitiative&logoColor=white" alt="OpenAPI" />
    </td>
  </tr>
</table>

**Segurança no CI:** CodeQL, Semgrep, Gitleaks, Trivy, OWASP Dependency-Check e Dependabot.  
**Em estudo:** Redis, RabbitMQ, Kafka e Kubernetes.

---

## Engenharia e DevSecOps

Padrões que sigo em projetos novos e que aplico progressivamente nos existentes.

<table width="100%">
  <tr>
    <td width="18%" valign="top"><b>Arquitetura</b></td>
    <td width="82%">Camadas (rotas, services, repositories), backend stateless, contrato OpenAPI antes da implementação e decisões difíceis de reverter registradas em ADRs</td>
  </tr>
  <tr>
    <td valign="top"><b>Segurança</b></td>
    <td>Segredos fora do código, senhas com hash (bcrypt/argon2), validação de entrada e autorização por objeto no servidor, CORS restrito e rate limiting em endpoints públicos</td>
  </tr>
  <tr>
    <td valign="top"><b>APIs</b></td>
    <td>Verbos e status HTTP semânticos, erros no formato Problem Details (RFC 9457) e compatibilidade de contrato, com versionamento quando houver quebra</td>
  </tr>
  <tr>
    <td valign="top"><b>Qualidade</b></td>
    <td>Testes de sucesso, erro e borda; testes de arquitetura; todo bug vira teste; commits pequenos e reversíveis; <code>main</code> sempre pronta para deploy</td>
  </tr>
  <tr>
    <td valign="top"><b>Pipeline</b></td>
    <td>GitHub Actions com testes e varreduras de segurança, como no PCP Inteligente. Este perfil também gera os cards abaixo por workflow próprio</td>
  </tr>
  <tr>
    <td valign="top"><b>Dados pessoais</b></td>
    <td>Minimização, controle de acesso e ausência de dados pessoais em logs, testes e commits, com atenção à LGPD</td>
  </tr>
</table>

---

## Formação e atuação

<table width="100%">
  <tr>
    <td width="34%"><b>Analista de Controle Interno</b></td>
    <td width="66%">Tecnologia aplicada à análise, rastreabilidade e automação de processos</td>
  </tr>
  <tr>
    <td><b>Análise e Desenvolvimento de Sistemas</b></td>
    <td>Carga horária concluída; aguardando confirmação do ENADE e colação de grau</td>
  </tr>
  <tr>
    <td><b>Engenharia Civil</b></td>
    <td>Graduação (previsão: 2027)</td>
  </tr>
  <tr>
    <td><b>Técnico em PCP</b></td>
    <td>Planejamento e Controle de Produção</td>
  </tr>
</table>

Estudo cada tema a fundo, sem copiar e colar: busco entender o porquê de cada decisão.

---

## GitHub

<div align="center">
<a href="https://github.com/Krsoliveira">
  <img alt="Resumo no GitHub" src="https://raw.githubusercontent.com/Krsoliveira/Krsoliveira/output/resumo.svg"/>
  <img alt="Linguagens mais usadas" src="https://raw.githubusercontent.com/Krsoliveira/Krsoliveira/output/linguagens.svg"/>
</a>
</div>
