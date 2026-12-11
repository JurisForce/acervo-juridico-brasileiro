<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Acervo Jurídico Brasileiro</h1>

<p align="center">
  <b>Precedentes, enunciados, legislação e decisões judiciais em um só lugar, com a fonte oficial preservada
  e atualização todos os dias.</b>
</p>

<p align="center">
  <img src=".github/assets/acervo.svg" alt="Acervo Jurídico Brasileiro em números, atualizado diariamente" width="960">
</p>

---

## O advogado não deveria ser a ponte entre vinte portais

Súmula num site, tema repetitivo em outro, lei estadual num diário oficial, acórdão num PDF sem busca. Boa parte da
pesquisa jurídica ainda é caça: abrir aba, copiar, conferir, perder o fio.

Este acervo existe para inverter essa conta. A JurisForce reúne o material jurídico público do país, organiza tudo num
formato único e mantém em cada registro o caminho de volta até a fonte oficial. A pesquisa passa a começar pelo
conteúdo, não pela busca do conteúdo.

> **Nossa missão:** simplificar a advocacia, democratizar o acesso à Inteligência Artificial e ajudar os advogados a
> alcançarem o ápice de suas carreiras.

### Por que confiar neste acervo

- **Fonte oficial em cada registro.** Ementa, enunciado e texto de norma entram literais, sem reescrita, com o link da
  origem: tribunais superiores, TRFs, TJs, TRTs, CJF, ENFAM, TCU, CNJ (Banco Nacional de Precedentes), Senado Federal, o projeto aberto
  [ctresb/leis](https://github.com/ctresb/leis) (MIT) e as demais fontes indicadas em cada arquivo.
- **Nada inventado.** Data ausente fica vazia; nenhum texto gerado por IA entra como dado oficial.
- **Atualizado todos os dias.** Um processo diário coleta o que é novo e publica só o que mudou, então o acervo
  acompanha o ritmo dos tribunais.
- **Identidade própria e estável.** Cada registro tem um ID JurisForce que não muda entre atualizações, para citar,
  cruzar e versionar sem retrabalho.

## Este acervo também é seu

Feito para quem advoga, pesquisa ou constrói ferramentas para o Direito. Se você estuda jurimetria, monta uma base de
pesquisa para o escritório ou quer entender como os tribunais decidem um tema, comece por aqui: os dados estão
organizados para isso.

## O que tem no repositório

<!-- acervo:inicio -->

**Retrato do acervo em 11/12/2026** (gerado automaticamente a cada atualização)

| Conteúdo | Registros |
|---|---:|
| Decisões judiciais (Releases) | 43.763.957 |
| Normas (federais, estaduais, municipais, atos de órgãos e tratados) | 1.201.538 |
| Enunciados | 29.928 |
| Precedentes qualificados | 16.768 |
| Decisões administrativas | 595 |

### O que tem aqui

- [x] **Precedentes qualificados**: súmulas, súmulas vinculantes, temas repetitivos e de repercussão geral, IRDR, IAC e afins, de 63 tribunais (16.768)
- [x] **Enunciados**: CJF, ENFAM, TCU (29.928)
- [x] **Decisões administrativas**: CVM (595)
- [x] **Legislação federal** (191.693 normas)
- [x] **Legislação estadual**: 27 unidades da federação (698.420)
- [x] **Legislação municipal**: 911 municípios em 26 estados (38.601)
- [x] **Atos de órgãos federais**: 90 órgãos e agências (272.663)
- [x] **Tratados internacionais** (161)
- [x] **Decisões judiciais de 2º grau e tribunais superiores** nos [Releases](../../releases): 43.763.957 decisões de 76 tribunais e órgãos, em 1.493 arquivos (27,7 GiB)
- [x] **Turmas recursais** dos juizados, incluídas nas decisões
- [x] **ID próprio e estável** em cada registro (prefixos `jfp-`, `jfe-`, `jfa-`, `jfn-`, `jfd-`)
- [x] **Fonte oficial preservada** em cada registro, com texto literal e datas em ISO 8601
- [x] **Atualização diária**, com novas partições publicadas sem reenviar o acervo inteiro
- [x] **Licença** CC BY-NC 4.0 ([LICENSE](LICENSE))
- [ ] Decisões de 1º grau (varas, comarcas e juizados): ainda não publicadas

<!-- acervo:fim -->

## Como os dados estão organizados

Todos os arquivos são **JSON Lines comprimidos** (`.jsonl.gz`): um registro por linha, em UTF-8.

```text
precedentes/<segmento>/<tribunal>/<tipo>.jsonl.gz
enunciados/<órgão>/<tipo>.jsonl.gz
decisoes-administrativas/<órgão>/<tipo>.jsonl.gz
legislacao/federal/<tipo>/<ano>.jsonl.gz
legislacao/estadual/<UF>/<tipo>/<década>.jsonl.gz
legislacao/municipal/<UF>/<município>/<tipo>.jsonl.gz
legislacao/atos-de-orgaos-federais/<órgão>/<tipo>/<década>.jsonl.gz
legislacao/tratados/<pasta>.jsonl.gz
```

As **decisões judiciais** ficam nos [Releases](../../releases), em arquivos
`<segmento>__<tribunal>__<período>.jsonl.gz` (período = ano até 2025; mês a partir de 2026), cada um com menos de 2 GB.
Exemplo para baixar todas as decisões de 2024 do TRF4:

```bash
gh release list -R JurisForce/acervo-juridico-brasileiro
gh release download <tag> -R JurisForce/acervo-juridico-brasileiro -p 'justica-federal__TRF4__2024*'
```

Processos em segredo de justiça não entram no acervo.

## Conheça a JurisForce

Este acervo é uma das bases da JurisForce, o sistema operacional do caso jurídico: casos, estratégia, prazos, equipe,
financeiro e pesquisa trabalhando no mesmo fluxo, com o contexto preservado do começo ao próximo passo.
A tecnologia assiste; o advogado decide.

<p align="center">
  <a href="https://jurisforce.com.br">
    <img src=".github/assets/landing-jurisforce.png" alt="Página inicial da JurisForce" width="900">
  </a>
</p>

<p align="center"><a href="https://jurisforce.com.br"><b>Conheça a JurisForce em jurisforce.com.br →</b></a></p>

---

<blockquote>
  <p><i>“Liberty is not a means to a higher political end. It is itself the highest political end.”</i></p>
  <p>“A liberdade não é um meio para um fim político mais elevado. Ela própria é o fim político mais elevado.”</p>
  <p>— Lord Acton (John Emerich Edward Dalberg-Acton), <i>The History of Freedom in Antiquity</i>, 1877</p>
</blockquote>

---

## Licença

Conteúdo organizado pela JurisForce e licenciado sob
**[Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE)**. Ao reutilizar, cite
"Acervo Jurídico Brasileiro, JurisForce" e mantenha a fonte original de cada registro.

**Uso comercial:** licença separada, sob consulta à JurisForce pelo [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
