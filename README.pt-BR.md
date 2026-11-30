<div align="center">

[English](README.md) · **🌐 Português (BR)**

<img src="app/public/logo-oase.svg" alt="OASE - Lar" width="220">

# OASE · Lar

**Sistema de gestão para instituições de longa permanência para idosos (ILPIs).**<br>
Roda no próprio computador do lar, funciona sem internet, não tem mensalidade e não depende de nenhum serviço externo.

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)](LICENSE)
![Versão](https://img.shields.io/badge/vers%C3%A3o-0.18.2-blue)
![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?logo=node.js&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-node%3Asqlite-003B57?logo=sqlite&logoColor=white)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias%20npm-0-brightgreen)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

</div>

---

## Sobre o projeto

O **OASE · Lar** nasceu de um pedido real: o Lar OASE (lar de idosos mantido pela Ordem Auxiliadora de Senhoras Evangélicas) fazia todo o controle à mão, sem registro. Os sistemas comerciais do setor são pagos, ficam na nuvem e exigem internet estável, o que nem sempre é realidade em instituições filantrópicas.

A proposta aqui é o oposto: **um sistema completo, simples de instalar e de manter**, que cabe num computador comum, guarda tudo num único arquivo de banco de dados e pode ser copiado, auditado e adaptado por qualquer instituição parecida.

> Projeto independente, sem vínculo com produtos comerciais. Desenvolvido por um estudante de Engenharia de Software, a partir das necessidades do dia a dia do lar.

## Destaques

- **Zero dependências npm.** Servidor em Node.js puro, banco SQLite embutido (`node:sqlite`) e interface em HTML, CSS e JavaScript sem framework. Não há `npm install`, nem `node_modules`, nem etapa de build.
- **Funciona offline.** Fontes, ícones e gráficos são locais. A internet só é usada uma vez, para baixar o Node.js portátil.
- **Instalação com dois cliques** no Windows: o `Iniciar Sistema.bat` baixa o Node.js portátil sozinho, sem precisar de administrador.
- **Acesso pelo celular** na rede interna, com QR Code.
- **Pensado para dados de saúde (LGPD):** login por pessoa, bloqueio de tela, auditoria de quem abriu e alterou cada ficha e backup cifrado. O banco de dados nunca vai para o repositório.
- **Impressão formal em A4**, com cabeçalho timbrado, rodapé numerado e linhas de assinatura, pronta para fiscalização e passagem de plantão.

## Módulos

| Grupo | O que faz |
|---|---|
| **Residentes** | Ficha completa com foto, saúde, alergias, grau de dependência (RDC 502/2021 da Anvisa), familiares, responsável e contato de emergência. Situação: no lar, hospitalizado, saiu ou faleceu, com data e motivo. |
| **Diário** | Livro de ocorrências por dia e por turno, com gravidade (normal, atenção, grave). Registros pendentes aparecem em destaque até serem resolvidos. Passagem de plantão em papel. |
| **Remédios** | Prescrições com horários fixos ou "se necessário", folha de administração do dia com um toque, alerta de alergia, bloqueio de dose em duplicidade e de marcação antecipada. |
| **Sinais vitais** | Ronda diária de todos os residentes, valores fora do normal em destaque, gráficos por medida (7, 30 ou 90 dias). |
| **Avaliações** | Escalas **Katz** (independência), **Braden** (risco de lesão por pressão) e **Morse** (risco de queda), com soma e classificação automáticas. |
| **PIA** | Plano Individual de Atenção em 7 áreas, com situação atual sugerida a partir dos dados do sistema, versões e prazo de revisão. |
| **Prontuário** | Visão única e imprimível que junta identificação, alergias, remédios, avaliações, sinais, vacinas e diário do período. |
| **Vacinas** | Painel por residente, cartão de vacinação imprimível e campanhas (ex.: gripe) para vários residentes de uma vez. |
| **Agenda e Tarefas** | Consultas, exames e atividades, com repetição, responsável e acompanhante. Tarefas com prazo e urgência. |
| **Estoque e Patrimônio** | Entradas, saídas e contagem, com aviso de item acabando ou vencido. A administração de remédios dá baixa no estoque e calcula "dá para N dias". Inventário de bens com histórico de manutenção. |
| **Equipe** | Cadastro de profissionais (CRM, COREN etc.) e escala mensal (12x36, 6x1, 5x2), com alerta de plantão sem cobertura. |
| **Financeiro** | Contas a pagar e a receber, mensalidades, resultado por categoria e recibo em duas vias com valor por extenso. Acesso restrito à administração. |
| **Configurações** | Usuários e perfis, backup automático cifrado (AES-256-GCM), QR Code de acesso, atualização por botão e trilha de auditoria. |

> As regras clínicas (faixas de normalidade dos sinais vitais, prazos de vacina, perguntas das escalas, modelo do PIA) são **provisórias** e precisam ser validadas pela responsável técnica de cada instituição antes do uso. Este software **não é um dispositivo médico** e não substitui a conferência profissional.

## Começando

### Requisitos

- Windows 10 ou 11 (o instalador automático é para Windows).
- Um navegador atual. Os outros computadores e celulares só precisam do navegador.
- Internet **apenas na primeira execução**, para baixar o Node.js portátil.

### Instalação e uso

```bash
git clone https://github.com/kevinhsdev/lar-oase.git
cd lar-oase
```

1. Dê dois cliques em **`Iniciar Sistema.bat`**. Uma janela preta abre (é o servidor funcionando, não a feche enquanto usa) e o navegador abre em `http://localhost:3001`.
2. Entre com o usuário inicial indicado no [`LEIA-ME.txt`](LEIA-ME.txt). **A troca da senha é obrigatória no primeiro acesso.**
3. Em **Configurações › Usuários**, crie uma conta para cada pessoa.
4. Para explorar sem dados reais: **Configurações › Geral › Carregar a demonstração** (residentes, equipe e valores fictícios, sem CPF).

### Outros sistemas

O sistema é Node.js puro e deve rodar em qualquer sistema com Node.js 22 ou mais novo (`cd app && node --no-warnings server.js`), mas só o fluxo do Windows foi testado. Contribuições com um iniciador para Linux e macOS são bem-vindas.

### Acesso pelo celular

**Configurações › Celular e rede › Liberar para o celular.** O sistema reinicia e mostra um QR Code. Use apenas na rede interna, nunca no Wi-Fi de visitantes. Por padrão, só o próprio computador acessa o sistema.

### Variáveis de ambiente

| Variável | Padrão | Efeito |
|---|---|---|
| `APP_PORTA` | `3001` | Porta do servidor |
| `APP_REDE` | (vazio) | Com `1`, libera o acesso pela rede sem passar pela tela de configurações |

## Segurança e privacidade

- **Senhas** guardadas com `scrypt` e sal individual. Sessões guardam apenas o hash do token.
- **Proteção contra tentativas:** 5 erros de senha geram 1 minuto de espera.
- **Bloqueio de tela** por inatividade, aplicado também no servidor (recarregar a página não contorna).
- **Auditoria:** quem fez o quê e quem abriu cada ficha, com filtro por pessoa, ação e residente.
- **Edição simultânea:** aviso quando duas pessoas alteram a mesma ficha.
- **Backup automático a cada 6 horas**, opcionalmente cifrado com **AES-256-GCM**, com restauração pela interface. Teste a restauração: backup que nunca foi restaurado não é backup.
- **O banco de dados e os backups nunca entram no repositório.** O `.gitignore` bloqueia `dados/`, `*.db`, backups, planilhas, fotos e PDFs.
- Ao relatar problemas ou abrir issues, **nunca publique dados reais de residentes**.

## Arquitetura

```
lar-oase/
├── Iniciar Sistema.bat        # inicia o servidor (baixa o Node.js portátil na 1ª vez)
├── LEIA-ME.txt                # guia rápido para quem usa o sistema
├── app/
│   ├── server.js              # servidor HTTP, sessões, autenticação e roteamento
│   ├── lib/                   # banco (SQLite), backup cifrado, atualização, dados de demonstração
│   ├── rotas/                 # uma rota de API por módulo (residentes, remédios, financeiro…)
│   └── public/                # interface: HTML, CSS e JS puro, um arquivo por módulo
├── ferramentas/               # teste automático, geração de PDFs de impressão, ícones, instalador do Node
├── HANDOFF.md                 # contexto, decisões e como criar módulos
└── LICENSE
```

**Decisões de projeto**

- **App web local, não nuvem.** Um computador é o servidor, os demais acessam pelo navegador. Os dados não saem da instituição.
- **Sem dependências.** Menos superfície de ataque e nada para quebrar com o tempo. O sistema continua funcionando daqui a 10 anos num computador sem internet.
- **Módulo novo = uma rota + uma tela.** O [`HANDOFF.md`](HANDOFF.md) descreve a arquitetura, o visual e o passo a passo para criar módulos.

## Testes

O teste automático sobe um servidor temporário (com banco numa pasta descartável, sem tocar nos dados reais), confere as regras do servidor pela API, carrega a demonstração e abre **todas as telas** no Edge em modo invisível (computador, celular e modo escuro), acusando qualquer erro de JavaScript:

```bash
node ferramentas/testar-telas.mjs
```

Para conferir o visual dos documentos impressos (gera um PDF A4 por documento em `ferramentas/prints/pdf`):

```bash
node ferramentas/imprimir-telas.mjs
```

## Roadmap

- [ ] Capturas de tela e vídeo de demonstração neste README
- [ ] Iniciador para Linux e macOS
- [ ] Validação das regras clínicas com profissionais de enfermagem
- [ ] Exportação dos dados em formatos abertos (CSV)
- [ ] Interface e documentação traduzidas

Ideias e sugestões são bem-vindas nas [issues](https://github.com/kevinhsdev/lar-oase/issues).

## Contribuindo

Contribuições são bem-vindas: correções, melhorias de acessibilidade, traduções, novos módulos e validação das regras de cuidado.

1. Faça um fork e crie uma branch (`git checkout -b minha-melhoria`).
2. Rode `node ferramentas/testar-telas.mjs` antes de enviar. Ele precisa terminar sem erros.
3. Use apenas dados fictícios em commits, issues e capturas de tela.
4. Abra um Pull Request descrevendo o que mudou, para que serve e como testar.

## Licença

Distribuído sob a licença **MIT**. Veja [`LICENSE`](LICENSE).

O nome, a marca e a logo da OASE pertencem à instituição e estão incluídos aqui apenas como parte da implantação de referência. Ao reutilizar o código em outra instituição, troque-os pelos seus.

## Autor

**Kevin Henrique Silva**, estudante de Engenharia de Software (UMC).

[GitHub](https://github.com/kevinhsdev) · [LinkedIn](https://linkedin.com/in/kevinhs07)
