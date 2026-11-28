# Plano técnico — melhorias do pedido

## Critérios de aceite

1. No checkout moderno, preencher nome, telefone, endereço e bairro a partir de `localStorage.acaiCustomerDetails`. A opção “Lembrar meus dados neste aparelho” fica marcada por padrão, pode ser desmarcada e, após pedido aceito, controla a persistência somente local. Não criar conta nem enviar preferências a novo endpoint.
2. Permitir até 20 camadas de qualquer opção paga (preço maior que zero), independentemente de sua categoria. A primeira custa o preço cadastrado; cada camada seguinte custa `max(0, preço-base - 100 centavos)`. Mostrar totais atualizados, enviar `optionLayers` em cada item e manter o servidor como autoridade de preço.
3. Incluir a aba “Favoritos” nas abas do cardápio. Permitir salvar uma combinação nomeada (produto, tamanho, opções, calda, camadas e observação), adicioná-la à sacola e removê-la. Favoritos funcionam sem login, ficam neste navegador e têm limite de 20.

## Decisões de implementação e segurança

Reaproveitar a chave e os campos locais existentes, preservando compatibilidade com checkout legado e preferências. Nome, telefone e endereço não serão enviados a novo serviço nem copiados para favoritos. O cliente pode desativar a lembrança; os controles de preferências existentes seguem disponíveis.

A API já aceita `optionLayers`; `src/services/pricing.js` contém parser, limite e fórmula em centavos, e `src/routes/orders.js` valida o mapa e persiste as camadas no snapshot JSONB do item. Atualizar a elegibilidade de camadas de “extra/mousse” para “qualquer opção paga”, no servidor e nas interfaces, rejeitando camadas para opções gratuitas. Sem migração ou acesso ao banco.

Itens e pedidos históricos sem `layers` continuam equivalendo a uma camada; snapshots antigos não serão recalculados. Corrigir os fluxos públicos de edição/repetição para transmitir e recalcular `optionLayers`, sem reduzir silenciosamente quantidades existentes.

Favoritos locais armazenam seleção/IDs e nome, não preços. No uso, revalidar produto, tamanho e opções contra o cardápio atual e calcular valor atual apenas para apresentação; a API continua recalculando o pedido. Escapar conteúdo renderizado e validar inputs no cliente e servidor existente.

## Verificação prevista

Atualizar testes unitários de elegibilidade e fórmula; executar `npm test`, `npm run lint` e `npm run format:check`; verificar sintaxe, checkout/favoritos e fluxo de camadas com Playwright se a aplicação puder iniciar sem acessar banco de produção. Revisar os arquivos finais e a integridade do ZIP. Não publicar nem implantar.
