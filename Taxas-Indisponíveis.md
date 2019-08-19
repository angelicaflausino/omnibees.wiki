# Taxas não disponíveis para venda
**Disponível para a versão 2.0**, o parceiro poderá incluir taxas que não estão à venda. Para adicionar é necessário informar **AvailRatesOnly=false**. A resposta terá vário roomrates. Cada RoomStay é para cada hotel (em caso de solicitação de vários hóteis) e a tarifa do quarto é uma combinação de RatePlan e RoomType

### Exemplo XML

`<a:RoomRate>
 <a:Availability>
 <a:RoomRateAvailability>
 <a:AvailabilityStatus>ClosedOut</a:AvailabilityStatus>
 <a:WarningRPH>575</a:WarningRPH>
 </a:RoomRateAvailability>
 </a:Availability>
</a:RoomRate>
<a:WarningsType>
 <a:Warnings>
 <a:Warning>
 <a:Code>575</a:Code>
 <a:Language>en</a:Language>
 <a:RPH>575</a:RPH>
 <a:ShortText>Closed restriction</a:ShortText>
 <a:Type>3</a:Type>
 </a:Warning>
 </a:Warnings>
</a:WarningsType>`

### Os valores possíveis para as taxas que não estão à venda são:

* **427 - NoAvailability**: Não há quartos disponíveis para as datas selecionadas
* **507 - OnRequest**: Tipo de quarto mediante pedido
* **575 - ClosedOut**: Restrição fechada (pelo menos um dia é fechado)
* **346 - OtherAvailable**: Fechado para chegadas (Data de check-in não permite reserva)
* **563 - OtherAvailable**: Fechado para partidas (Data de check-out não permite reserva)    
* **51  - UnableToProcess**: Preços não carregados no sistema no hotel
* **169 - Exclusive**: Código do agente é inválido ou a taxa é exclusiva para as agências
* **569 - Exclusive**: Código do grupo é inválido ou a taxa é exclusiva para grupos
* **536 - Exclusive**: Código promocial é inválido ou a taxa é exclusiva para os códigos promocionais
* **397 - OtherAvailable**: Número inválido de Adultos (número de adultos não é permitido no quarto)
* **138 - OtherAvailable**: Número inválido de Crianças (número de crianção incompatível com o permitido)
* **409 - LOS_Restricted**: Restrição de duração máxima da estadia (quantidade de permanência é inferior ao total de dias)
* **142 - OtherAvailable**: Regras de ocupação não cumprida (Número de pessoas é maior que o esperado)
* **411 - LOS_Restricted**: Restrição de duração mínima de estadia (quantidade de permanência é superior ao total de dias)
* **441 - RatePlanClosed**: Taxa solicitada não está disponível para toda a estadia (taxa não está ativa no hotel)
* **404 - RatePlanClosed**: Período inválido (taxa não está à venda para o período informado)
* **109 - LOS_Restricted**: Não é possível reserva a chegada (Dia de check-in próximo a data da reserva)
* **560 - LOS_Restricted**: Estadia indisponível para as restrições de disponibilidade (A estadia não é compatível com o número de dias esperado pelo hotel)           