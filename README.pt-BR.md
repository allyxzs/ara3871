# Planejador de Estudo Acessível · ARA 3871

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Estudo Acessível logo">

**Planejador de adaptações de estudo acessível com etapas, custos estimados e prioridades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador de adaptações de estudo acessível com etapas, custos estimados e prioridades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ordene as adaptações para cada etapa destravar a próxima para quem é afetado.
- Custos aqui são suas estimativas: peça orçamentos reais antes de comprometer verba.
- Etapas prioritárias removem bloqueios completos, não são as mais fáceis.
- Reveja o plano com quem usa a adaptação, não só sobre essas pessoas.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38710> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Etapas de adaptação planejadas** = `28.0`
- **Semanas disponíveis** = `8.0`
- **Custo estimado por etapa** = `150.0`
- **Etapas prioritárias primeiro** = `5.0`

Saídas:

- **Custo total estimado**: `4200.0`
- **Etapas por semana**: `3.5`
- **Parcela prioritária (%)**: `17.86`
- **Dias do plano**: `56.0`

```console
$ ./bin/ara3871 demo
Accessible Study Planner
{"agent": "ara3871", "name": "Accessible Study Planner", "inputs": [28.0, 8.0, 150.0, 5.0], "result": [4200.0, 3.5, 17.86, 56.0]}
$ ./bin/ara3871 calculate 28.0 8.0 150.0 5.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3871","port":38710}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
