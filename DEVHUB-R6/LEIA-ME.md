# DEVHUB R6

Abra DEVHUB.html e entre em Modelos 3D.

## Conjuntos combinados

Cada cabeça corresponde ao tórax, ao traje e às pernas de seu tema. A ordem de montagem é cabeça, tórax, roupa, pernas e montagem. Depois de escolher cada peça, o site mostra a opção seguinte daquele tema. Você pode voltar pelas etapas ou abrir Montagem para ver as peças juntas.

Temas incluídos: samurai, ninja, viking, cavaleiro, pirata, rei, guerreira, Black Power, mago e ciborgue. Os tons dos tórax foram associados às cores das respectivas cabeças. Cada perna tem proporção R6 de 1 × 2 × 1 stud. As roupas e pernas têm detalhes e mapas PBR procedurais.

## Importar no Roblox Studio

1. Em **Montagem**, selecione uma cabeça, um tórax e pernas. Aguarde o modelo aparecer e clique em **Baixar modelo montado (.GLB)**.
2. No Roblox Studio, pare o Play/Teste. Clique em **Arquivo**, no canto superior esquerdo, depois em **Importar**. Selecione `DEVHUB_R6.glb`, deixe **Importar somente como um modelo** e **Adicionar à área de trabalho** ligados e desligue **Fazer o upload para a Roblox**.
3. Use **Move** (tecla `2`) para posicionar o modelo no mapa e salve o place.

## Script de cores

Se o Studio importar a montagem sem as cores, use **Copiar script de cores** ao lado do botão de download. Importe o modelo para o Workspace com o nome padrão `AuxScene`. Crie um **Script** em **ServerScriptService**, cole o código copiado e inicie o Play para aplicar as cores aos MeshParts. O script roda no Play; as cores aplicadas em runtime não ficam gravadas no modo Edit.

O arquivo baixa como um modelo visual estático: a importação facilita posicionar a montagem no mapa, mas não cria um personagem animado com juntas R6.

## Roblox Studio

Os tórax ficam em ReplicatedStorage → DEVHUB_LIBRARY → TORSOS. As roupas ficam em CLOTHES_THEMED e os pares de pernas em LEGS. As dez cabeças temáticas originais ficam em HEADS. As prévias ficam nas pastas DEVHUB_Colecao_R6_Preview, DEVHUB_Temas_R6_Preview e DEVHUB_LEGS_R6_Preview no Workspace.

Para preservar as alterações deste place, use File → Save to Roblox ou File → Save to File no Roblox Studio. O Studio informou que este place ainda não tem um destino salvo.

## Visualização

Three.js e Blockly carregam pelas dependências CDN já usadas pelo DEVHUB. É necessária conexão com a internet e WebGL.


