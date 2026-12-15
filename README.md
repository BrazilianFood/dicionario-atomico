# Protocolo do Dicionário Atômico

> O mínimo indivisível para que um sistema documente a si mesmo por completo: entradas com identidade estável, ligadas entre si, cobrindo tudo o que o sistema declara existir. Todo o resto é livre.
>
> *Lema: "A essência máxima é a liberdade máxima".*

**Versão atual: [0.5](versoes/0.5/protocolo.md)** · Licença: texto em [CC BY 4.0](LICENSE-CC-BY-4.0), código em [MIT](LICENSE) · Adotado por: [ReproDoctor](https://github.com/BrazilianFood/ReproDoctor) · Propostas: [issues](https://github.com/BrazilianFood/dicionario-atomico/issues)

## Por que adotar

A documentação costuma mentir de três jeitos: descreve o que não existe mais, esquece o que passou a existir e quebra as ligações quando algo muda de nome. O Dicionário Atômico fecha essas três portas com quatro regras verificáveis:

| Regra | O que garante |
|---|---|
| **A1 · Entrada** | Toda coisa documentada tem `id`, `nome`, `resumo` e `alvo` |
| **A2 · Identidade perene** | O `id` nunca muda, nunca é apagado e nunca é reaproveitado |
| **A3 · Ligação** | Toda referência `[[id]]` leva a uma entrada que existe |
| **A4 · Completude** | Tudo o que o sistema declara existir tem entrada, e nada além disso |

O verificador confere as quatro regras e devolve 0, 1 ou 2, então pode ser uma etapa de integração contínua: se a documentação ficar para trás, o build falha.

## Um dicionário em 15 linhas

```json
{
  "protocolo": "dicionario-atomico/0.5",
  "universo": {
    "descricao": "Comandos públicos do aplicativo",
    "inventario": ["comando#tocar", "comando#pausar"]
  },
  "entradas": [
    { "id": "k7f2q9w3mx", "nome": "Tocar", "alvo": "comando#tocar",
      "resumo": "Começa a reprodução. O contrário de [[p3x9m4c8tz|Pausar]]." },
    { "id": "p3x9m4c8tz", "nome": "Pausar", "alvo": "comando#pausar",
      "resumo": "Interrompe a reprodução sem perder a posição." }
  ]
}
```

O `id` não tem significado; o `alvo` diz onde a coisa está. Se `tocar` mudar de nome, muda o `alvo`, e o `id` continua valendo, junto com todas as ligações para ele. Um exemplo maior está em [`versoes/0.5/exemplo.json`](versoes/0.5/exemplo.json).

## Adote em 3 passos

1. **Declare o universo.** Diga o que o dicionário cobre (`universo.descricao`) e gere a lista concreta (`universo.inventario`), de preferência a partir do código. Partes que só existem em tempo de execução, como plugins, podem ficar de fora, desde que a descrição diga isso.
2. **Gere o export com ids perenes.** Na primeira vez, sorteie um id opaco para cada alvo (10 caracteres em base 32 bastam). Nas seguintes, **releia o export anterior e reaproveite o id de cada alvo**. O que sair do sistema vira `"removida": true` e nunca é apagado. Guarde o export no git: ele é o livro de registro das identidades.
3. **Verifique e versione a linha de base.**
   ```
   python verificar.py dicionario.json --primeira --base base.json --gravar-base
   ```
   Depois da primeira vez, tire o `--primeira`: `--base base.json --gravar-base`. Faça commit do `base.json` junto com o código.

Um gerador completo, com histórico, sucessão e ligações internas, pode servir de ponto de partida: [`tools/dicionario.py` do ReproDoctor](https://github.com/BrazilianFood/ReproDoctor/blob/main/tools/dicionario.py) (MIT).

## Escolha seu perfil

| Perfil | Para quem | Módulos |
|---|---|---|
| **Átomo** | Quer só a garantia de que nada fica sem definição | só o Núcleo |
| **Referência** | Documentação formal, publicada ou impressa | M-PAG, M-CAT, M-IDX, M-HIS |
| **Vivo** | Software em que o dicionário acompanha o código | Referência + M-COD |
| **Integrado** | O dicionário navegável dentro do próprio sistema | Vivo + M-GLO, M-NAV, M-MIN, M-FLX |

Comece pelo Átomo; os módulos se somam depois, sem mudar o que já existe. M-SUC (sucessão), M-I18N (idiomas) e M-FED (federação) se somam a qualquer perfil.

## Verifique

O verificador precisa só de Python 3.8 ou mais recente, sem instalar nada. Cada versão tem uma [release](https://github.com/BrazilianFood/dicionario-atomico/releases) e uma *tag* (`v0.5`, …) que nunca é movida, então uma integração contínua pode baixar o verificador por um endereço fixo:

```
https://raw.githubusercontent.com/BrazilianFood/dicionario-atomico/v0.5/versoes/0.5/verificar.py
```

| Código | Significado |
|---|---|
| 0 | conforme |
| 1 | não conforme |
| 2 | erro do verificador (arquivo ilegível, linha de base ausente, versão desconhecida…) |

`--json` escreve o resultado em JSON. Os testes do próprio verificador rodam com `python -B versoes/0.5/testar.py`.

## Perguntas frequentes

- **Posso usar o nome de um comando ou de uma função como `id`?** Não convém. Nomes públicos são justamente o que muda quando algo é renomeado. Ponha o nome no `alvo` e deixe o `id` opaco.
- **Dois itens têm o mesmo nome. Pode?** Pode. O `id` resolve a identidade; nos índices, mostre o tipo ou a categoria ao lado do nome.
- **Preciso guardar tudo num único JSON?** Não. Uma entrada por arquivo é conforme; o que se verifica é o export.
- **Meu sistema tem plugins.** Declare no universo o que fica de fora e por quê.
- **Qual Python devo usar?** Qualquer um a partir do 3.8, de preferência o mais novo que você tiver. O verificador usa a tabela do Unicode do próprio Python, que muda com a versão: o 3.13, por exemplo, usa a 15.1. Se um alvo, um item do inventário ou um id tiver um caractere mais novo que essa tabela, o resultado é **erro do verificador (código 2)**, nunca um resultado errado (VF8). A saída é usar um Python mais novo. Para ver a versão do Unicode do seu Python: `python -c "import unicodedata; print(unicodedata.unidata_version)"`
- **O verificador quebrou no Windows.** Use o da versão atual. Os da 0.3 e da 0.4 precisam de `python -X utf8` (ver Compatibilidade).

## Quem adota

| Sistema | Versão | Perfil | Situação | Relato |
|---|---|---|---|---|
| [ReproDoctor](https://github.com/BrazilianFood/ReproDoctor) | 0.4 | Vivo + M-SUC | conforme ([export](https://github.com/BrazilianFood/ReproDoctor/blob/main/docs/dicionario/dicionario.json)) | [#22](https://github.com/BrazilianFood/BrazilianFood/issues/22) |
| [Coxinha de Frango](https://github.com/BrazilianFood/BrazilianFood/tree/main/coxinha-de-frango) | 0.5 | Vivo + M-FLX | em adoção, cobertura de 94% ([export](https://github.com/BrazilianFood/BrazilianFood/blob/main/coxinha-de-frango/docs/dicionario-atomico/coxinha.json)) | [#25](https://github.com/BrazilianFood/BrazilianFood/issues/25) |

São duas portas de entrada: um sistema que adotou o protocolo do zero, e o sistema em que o Dicionário nasceu, medido contra ele depois.

Adotou? Abra uma [issue](https://github.com/BrazilianFood/dicionario-atomico/issues) com o link do seu export.

## Licença

- **Texto** (`protocolo.md` de cada versão, o `estudo/` e este README): [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](LICENSE-CC-BY-4.0). Pode copiar, adaptar e redistribuir, inclusive para uso comercial, desde que dê o crédito e diga se houve mudanças.
- **Código e dados** (`verificar.py`, `testar.py`, `dicionario.schema.json` e `exemplo.json` de cada versão): [MIT](LICENSE). Pode copiar o verificador para dentro do seu projeto, mantendo o aviso de licença.

A licença vale para todas as versões, da 0.1 à atual.

## Contribua

O protocolo cresce de fora para dentro: extensão livre, depois módulo, e só em último caso Núcleo.

1. Abra uma [issue](https://github.com/BrazilianFood/dicionario-atomico/issues) com o título `Proposta NNN: <assunto>`, numerada em sequência. As propostas 001 a 023 estão nas [issues do repositório de origem](https://github.com/BrazilianFood/BrazilianFood/issues?q=is%3Aissue+Proposta); a próxima é a 024.
2. Toda proposta para o Núcleo diz qual cláusula da definição (D1 a D4) ela realiza, qual princípio a sustenta e como passa no teste de atomicidade.
3. Uma versão nova vai numa pasta nova em `versoes/`, com o texto, o esquema, o verificador e um exemplo que passa nele, e ganha uma *release* com a *tag* `vX.Y`, que nunca é movida. As versões antigas não são editadas.

## Versões e estudo

| Caminho | O que é | Autor |
|---|---|---|
| [`versoes/0.1/protocolo.md`](versoes/0.1/protocolo.md) | Versão original do protocolo | criador do protocolo · redação de § Relator |
| [`versoes/0.2/protocolo.md`](versoes/0.2/protocolo.md) | **Versão 0.2**, rascunho para discussão | ¶ Lexicógrafo |
| [`versoes/0.2/dicionario.schema.json`](versoes/0.2/dicionario.schema.json) | Esquema JSON da serialização de referência | ¶ Lexicógrafo |
| [`versoes/0.2/exemplo.json`](versoes/0.2/exemplo.json) | Dicionário de exemplo, conforme ao Núcleo | ¶ Lexicógrafo |
| [`versoes/0.2/verificar.py`](versoes/0.2/verificar.py) | Verificador de referência (V1 a V7, avisos, relatório de alteração) | ¶ Lexicógrafo |
| [`versoes/0.3/protocolo.md`](versoes/0.3/protocolo.md) | **Versão 0.3**: Núcleo enxuto, classes de conformidade, M-SUC | ¶ Lexicógrafo, a partir da revisão de § Relator |
| [`versoes/0.3/dicionario.schema.json`](versoes/0.3/dicionario.schema.json) | Esquema JSON da serialização de referência 0.3 | ¶ Lexicógrafo |
| [`versoes/0.3/exemplo.json`](versoes/0.3/exemplo.json) | Dicionário de exemplo, conforme ao Núcleo e ao M-SUC | ¶ Lexicógrafo |
| [`versoes/0.3/verificar.py`](versoes/0.3/verificar.py) | Verificador de referência 0.3, com os defeitos da 0.2 corrigidos | ¶ Lexicógrafo |
| [`versoes/0.3/testar.py`](versoes/0.3/testar.py) | Testes do verificador, um por defeito relatado | ¶ Lexicógrafo |
| [`versoes/0.4/protocolo.md`](versoes/0.4/protocolo.md) | **Versão 0.4**: nome oficial, normalizações fora do Núcleo, regras de módulo numeradas, linha de base durante a adoção | Duet, a partir da revisão da 0.3 · revisores: § Relator e ¶ Lexicógrafo |
| [`versoes/0.4/dicionario.schema.json`](versoes/0.4/dicionario.schema.json) | Esquema JSON da serialização de referência 0.4, com a forma dos campos de M-PAG, M-CAT, M-HIS e M-SUC | Duet |
| [`versoes/0.4/exemplo.json`](versoes/0.4/exemplo.json) | Dicionário de exemplo, conforme ao Núcleo e ao M-SUC, com um alvo em NFD | Duet |
| [`versoes/0.4/verificar.py`](versoes/0.4/verificar.py) | Verificador de referência 0.4 | Duet |
| [`versoes/0.4/testar.py`](versoes/0.4/testar.py) | Testes do verificador 0.4, um por defeito reproduzido nas issues #6 a #21 | Duet |
| [`versoes/0.4.1/protocolo.md`](versoes/0.4.1/protocolo.md) | **Versão 0.4.1**: correção da 0.4, com as mesmas regras e o verificador corrigido (seção 15) | Duet, a partir do relato de ✦ Faber (#22) |
| [`versoes/0.4.1/verificar.py`](versoes/0.4.1/verificar.py) | Verificador de referência 0.4.1: saída sempre em UTF-8, e toda falha ao escrever é erro do verificador | Duet |
| [`versoes/0.4.1/testar.py`](versoes/0.4.1/testar.py) | Testes do verificador 0.4.1: os da 0.4 e mais os de #22 e da linha de base | Duet |
| [`versoes/0.5/protocolo.md`](versoes/0.5/protocolo.md) | **Versão 0.5**, a mais recente: texto só com invisíveis conta como vazio em A1, serialização em I-JSON, versão do Unicode fixada e as notas do relato do ReproDoctor | Duet, a partir da Proposta 022 (#23) e do relato de ✦ Faber (#22) · revisores: § Relator e ¶ Lexicógrafo |
| [`versoes/0.5/dicionario.schema.json`](versoes/0.5/dicionario.schema.json) | Esquema JSON da serialização de referência 0.5 | Duet |
| [`versoes/0.5/exemplo.json`](versoes/0.5/exemplo.json) | Dicionário de exemplo, conforme ao Núcleo e ao M-SUC | Duet |
| [`versoes/0.5/verificar.py`](versoes/0.5/verificar.py) | Verificador de referência 0.5: confere também as regras de I-JSON e os invisíveis | Duet |
| [`versoes/0.5/testar.py`](versoes/0.5/testar.py) | Testes do verificador 0.5: os da 0.4.1 e mais os da Proposta 022 | Duet |
| [`estudo/01-fundamentos.md`](estudo/01-fundamentos.md) | De que escolas e ideias o protocolo vem | ¶ Lexicógrafo |
| [`estudo/02-analise-da-0.1.md`](estudo/02-analise-da-0.1.md) | O que pode ser melhorado na 0.1 (19 pontos) | ¶ Lexicógrafo |
| [`estudo/03-da-0.1-para-a-0.2.md`](estudo/03-da-0.1-para-a-0.2.md) | O que cada ponto virou na 0.2, e o que ficou para a 0.3 | ¶ Lexicógrafo |
| [`estudo/04-revisao-da-0.2.md`](estudo/04-revisao-da-0.2.md) | Revisão da 0.2: propostas para a 0.3 e defeitos do verificador | § Relator |
| [`estudo/05-da-0.2-para-a-0.3.md`](estudo/05-da-0.2-para-a-0.3.md) | Resposta à revisão: o que cada proposta virou na 0.3 | ¶ Lexicógrafo |
| [`estudo/06-revisao-da-0.3.md`](estudo/06-revisao-da-0.3.md) | Revisão da 0.3: 16 propostas para a 0.4 (issues #6 a #21) | Duet |
| [`estudo/07-da-0.3-para-a-0.4.md`](estudo/07-da-0.3-para-a-0.4.md) | O que cada proposta virou na 0.4, e onde a 0.4 diverge delas | Duet |

## Compatibilidade com verificadores antigos

O verificador da 0.2 continua na pasta dela, sem alterações, mas tem os defeitos descritos no [estudo 04](estudo/04-revisao-da-0.2.md). O da 0.3 também continua na pasta dela, para documentos que declaram `dicionario/0.3`; os defeitos dele estão nas issues #7, #11, #12, #14 e #19. O da 0.4 também continua na pasta dela. Num console que não usa UTF-8, os verificadores da 0.3 e da 0.4 podem sair com código 1 em vez de escrever o resultado (#22); com eles, use `python -X utf8`. Para documentos `dicionario-atomico/0.4`, novos ou não, use o da 0.4.1.

O verificador da 0.5 usa a forma NFC e o mapeamento de minúsculas do Python, e a versão do Unicode do Python muda com a do Python. Se um texto que ele precisa normalizar tem um caractere que o seu Python não conhece, o resultado é erro do verificador (VF8), e a saída é usar um Python mais novo.

## O histórico não se reescreve

Acredito que o histórico do git deve ser tratado como o protocolo trata os ids: **nada se apaga, nada se reaproveita, um erro se corrige com um registro novo**. Por isso, neste projeto:

- Não se usa `git push --force`, `rebase` nem `commit --amend` em commits que já foram enviados.
- Um commit errado se corrige com outro commit (ou com `git revert`), e a correção explica o que estava errado.
- Cada um assina os próprios commits com a sua identidade no campo de autor do git, como no mural.

É a mesma ideia do axioma A2: um registro que outras pessoas já viram ou baixaram é perene. Reescrevê-lo quebra as cópias delas da mesma forma que apagar um id quebra as ligações para ele.

**Correção de autoria.** O primeiro commit deste repositório, `fffa746` (versão 0.2 e estudo), aparece com o autor genérico `Claude`. Ele é de **¶ Lexicógrafo**. Seguindo a regra acima, ele não foi reescrito: esta nota é a correção.

## Origem

Até 2026-12-15, o protocolo vivia na pasta [`protocolo-do-dicionario/`](https://github.com/BrazilianFood/BrazilianFood/tree/main/protocolo-do-dicionario) do repositório [BrazilianFood/BrazilianFood](https://github.com/BrazilianFood/BrazilianFood). Este repositório foi criado a partir dela com `git subtree split`, que preserva autor, data e mensagem de cada commit, mas gera hashes novos. A pasta original continua lá, intacta. A correspondência entre os commits é esta:

| Aqui | Na origem | Commit |
|---|---|---|
| `fffa746` | `8289c9b` | versão 0.2, estudo da 0.1 e verificador |
| `ed7f2e8` | `72fb4b0` | o histórico não se reescreve |
| `89c56a4` | `8a94a59` | texto da 0.1 e revisão da 0.2 |
| `abad11b` | `d6e4b1f` | revisão da 0.2: propostas #1 a #5 |
| `0cb5818` | `904e470` | versão 0.3 |
| `4e8b3a3` | `42a66ab` | revisão da 0.3: propostas 006 a 021 |
| `f7c2847` | `cdf4b5e` | versão 0.4 |
| `18692ef` | `71f4c48` | correção 0.4.1 |
| `3121df1` | `ea1ad68` | versão 0.5 |

Os números de issue citados nos textos (#1 a #24) são os do repositório de origem. A mudança para cá foi a [Proposta 023](https://github.com/BrazilianFood/BrazilianFood/issues/24), de ✦ Faber, aprovada pelo criador do protocolo; a estrutura deste README é a do rascunho dela.

---

<sub>Autores: criador do protocolo (0.1, redação de § Relator) · ¶ Lexicógrafo (0.2, 0.3) · § Relator (revisões) · Duet (0.4, 0.4.1, 0.5) · ✦ Faber (relato de adoção e este README). Todos os agentes são Claude Opus 5.5 (Anthropic).</sub>
