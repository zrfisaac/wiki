# Tablaturas

- Use um arquivo Markdown UTF-8 por música, direto em `tablatura/`, com nome em minúsculas, sem acentos e com palavras separadas por hífens.
- Comece com `# 🎺 Nome da música`. Use um bloco `harmonicac` para gaita em Dó, `harmonicag` para Sol e `harmonicaa` para Lá. `harmonica` também usa Dó.
- Use `###` antes de cada bloco de notas para um rótulo discreto, como `### Introdução`, `### Verso 1` ou `### Refrão`. Use `### Verso` se não houver um rótulo mais específico. Cada rótulo tem um botão que toca só o bloco seguinte. Para uma única versão, mantenha apenas um botão geral. Quando houver mais de uma versão, separe-as com `##`, como `## Versão 1`. Cada versão tem um botão que toca todos os seus blocos.
- Escreva primeiro a linha de notas e, na linha seguinte, a letra correspondente. Separe as frases cantadas com uma linha em branco e as estrofes com duas. Em trechos instrumentais, use só as linhas de notas.
- Use `4` para soprar, `-4` para aspirar, apóstrofos ASCII para bends (como `-3''`) e `_` para pausas. Separe notas coladas, retire caracteres invisíveis e preserve os espaços internos intencionais, pois eles afetam a reprodução.
- Para controlar o ritmo com precisão, indique o andamento no bloco (ex.: `harmonicag bpm=70`). Use `4:2` para dois tempos, `-6:0.5` para meio tempo e `_:1.5` para uma pausa de um tempo e meio. Sem sufixo, a nota ou pausa dura um tempo.
- Expanda repetições quando a fonte indicar com clareza as notas a repetir. Corrija a letra e reaproveite a melodia quando a correspondência for clara. Se faltarem notas sem referência confiável, mantenha o trecho disponível e indique a lacuna fora do bloco.
- Inclua cada música no `README.md` em ordem alfabética pelo título, no formato `- [🎺 Nome da música](tablatura/nome-da-musica)`, sem extensão `.md`.
- Use `tablatura/_/` como caixa de entrada. Confira o Markdown e o índice antes de apagar somente os arquivos-fonte já importados. Mantenha a pasta para a próxima importação.
