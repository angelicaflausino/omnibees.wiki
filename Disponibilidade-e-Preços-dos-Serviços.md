# Descrição _(Description)_

Essas mensagens fornecem informações sobre disponibilidades e preços sobre um hotel específico por identificação de hotel ou sobre uma faixa de pesquisa de hotéis com critérios detalhados, como código IATA, código do país, código do estado, código da cidade, classificação etc. para filtrar e como obter códigos está na seção Mensagens.

> Este método pode responder a solicitações com paginação ou sem paginação. Para usar a paginação, basta preencher o número da página e o tamanho da página que você precisa. Se não precisar usar a paginação, o número da página de tags e o tamanho da página devem ser passados ​​como nulos.

Quando a paginação é usada, você pode saber se há mais hotéis disponíveis verificando a propriedade RoomStaysType.MoreIndicator.
Para contar quantas taxas são retornadas, basta verificar o tamanho da matriz em RoomStaysType.RoomStays.

Para a pesquisa retornar os hotéis mais avaliados é necessário enviar `bestonly=true`.

**Nota**:
  * Quando crianças são incluídas na pesquisa é necessário informar a idade de cada uma.
  * Códigos de Países, Estados e Cidades poderão ser obtidos pelos métodos GetCountryList, GetStateList e GetCityList.