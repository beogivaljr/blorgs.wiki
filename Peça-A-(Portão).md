## Características gerais

Essa peça trata da questão de nomes que começam muito específicos mas deveriam ser mais genéricos.

Exemplos (específico -> genérico):
* `activate_x()` -> `toggle_x()`
* `hide()` -> `toggle_visibility()`

### Resumo

Será usado um portão que abre abaixando para dentro da terra. A primeira função dele é dar passagem para áreas que não podiam ser acessadas anteriormente. A segunda função é a de ponte, quando se estiver andando em cima do muro. A terceira é a de elevador, para levar o jogador até a parte de cima do muro.

## 1º Nível
No primeiro nível o jogador será induzido a criar uma função com o nome `open(gate)`, e ele deve usar essa função para resolve-lo sem problemas. Nesse nível já será também introduzida uma escada que será importante para compreender o próximo nível.

![](https://github.com/beogivaljr/blorgs/blob/4067fd6cb92156ec968eb8c9bf61c5e7ee976df8/doc_resources/level_design/piece_a/Blorgs%20Level%20Design.jpg)

## 2º Nível
No segundo nível é esperado que os jogadores descubram que `open(gate)` na verdade também serve para fechar o portão, pois isso será indispensável para que um dos jogadores termine o nível. Esse jogador precisará subir uma escada e andar por cima do muro, usando o portão, quando fechado, para chegar ao outro lado. Nesse momento um novo possível nome para a função poderia ser `toggleOpenClose(gate)`.

![](https://github.com/beogivaljr/blorgs/blob/4067fd6cb92156ec968eb8c9bf61c5e7ee976df8/doc_resources/level_design/piece_a/Blorgs%20Level%20Design-2.jpg)

## 3º Nível
No terceiro nível um novo truque mostrará ao jogador que o portão tem ainda mais uma função, a de um elevador. A falta de uma escada nesse nível deve forçar um dos jogadores a usar o portão como uma especie de elevador para subir no muro e chegar no final. Um novo nome para a função em questão então poderia ser `ToggleRaiseLower(gate)`.
![](https://github.com/beogivaljr/blorgs/blob/4067fd6cb92156ec968eb8c9bf61c5e7ee976df8/doc_resources/level_design/piece_a/Blorgs%20Level%20Design-3.jpg)
