# Pinha

Site institucional da **Pinha** — a plataforma privada de IA.

**Marcas e camadas:** **Ping Hai** (平海) é a **empresa** — a entidade comercial,
quem assina a entrega e recebe o contato. **Pinha** é o **produto** — a plataforma
privada de IA que este site apresenta. **AI Factory** é o motor que a plataforma roda
por dentro, e não é a marca pública. Ver `COERENCIA.md` no monorepo de trabalho
(`~/dev/pinha/docs/COERENCIA.md`).

Página única, estática: HTML + CSS + JS inline. Sem framework, sem build,
sem dependências, sem backend, sem cookies, sem requisição externa (só a fonte
do Google Fonts).

## O que a página mostra

- **A tese:** privacidade não se garante em instrução de prompt; ela mora na
  arquitetura ao redor do modelo (fronteira determinística).
- **Fluxo interativo, rotulado como exemplo ilustrativo:** quatro cenários
  (`200`, `403`, sanitizado, `503`) sobre cinco pontos de controle. Sem dados reais.
- **Quatro decisões de engenharia, stack e leitura técnica** (artigo e ficha técnica).
- **Modo apresentação:** tecla `P` ou botão no menu; cada seção vira um slide
  (`←`/`→`/espaço navegam, `F` tela cheia, `Esc` sai).

## O que a página NÃO afirma

Nome de cliente, adoção comercial (é **um** cliente), benchmark publicado, SLA,
preço, prazo, "líder", "estado da arte". Nomes de componentes de stack (Presidio,
Keycloak, vLLM etc.) aparecem como decisões técnicas, não como oferta comercial.
O número de testes (722) é o da aceitação em 09/2026, não o atual.

## A ideia da marca

A **pinha** é o fruto da araucária: uma estrutura fechada que protege a semente do
frio e a libera só na hora certa. É a metáfora do produto — o conhecimento da
empresa fica guardado, e é liberado quando e para quem deve ser liberado.

> *"Em IA corporativa, privacidade não é uma promessa de termos de uso; é o desenho
> físico e lógico do sistema."*

## Verificar localmente

```sh
xdg-open index.html
# ou
python3 -m http.server 8899
```

## Publicar (GitHub Pages)

O site é servido pela branch `main`, na raiz do repositório, com Pages já ativado
(`source: main /`, HTTPS forçado).

URL: **https://patrickcmserrano.github.io/pinha/**

## Licença

Conteúdo e código são proprietários. Todos os direitos reservados.
