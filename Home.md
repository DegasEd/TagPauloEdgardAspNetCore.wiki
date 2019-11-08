<div>

<span class="c5"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 4.00px;">![](images/image2.png "horizontal line")</span>

</div>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 6.67px;">![](images/image3.png "linha horizontal")</span>

# <span class="c37">TAG TECNOLOGIA PARA O SISTEMA FINANCEIRO S.A</span>

### <span class="c26">Rua Gomes de Carvalho, 1609</span>

### <span class="c26">Vila Olímpia, São Paulo, SP, 04547-006  
### (55) (11)9122-8525</span>

# <span>CASO DE USO</span><span class="c24"> - SDK</span>

### <span class="c33">6 de novembro de 2019</span>

# <span class="c12">VISÃO GERAL</span>

<span class="c5">        Construção de SDK de Integração.</span>

# <span class="c12">OBJETIVOS</span>

<span class="c5">Facilitar a integração de Agendas entre a Adquirente e a Registradora.</span>

# <span>MARCOS</span>

<span class="c5"></span>

<a id="t.2dd188a10469d0a0edb665d58f302f2f19d694c4"></a><a id="t.0"></a>

<table class="c18">

<tbody>

<tr class="c14">

<td class="c22 c20" colspan="1" rowspan="1">

<span class="c4">Versão</span>

</td>

<td class="c15 c20" colspan="1" rowspan="1">

<span class="c4">Data</span>

</td>

<td class="c19 c20" colspan="1" rowspan="1">

<span class="c4">Responsável</span>

</td>

<td class="c16 c20" colspan="1" rowspan="1">

<span class="c4">Observação</span>

</td>

<td class="c28 c20" colspan="1" rowspan="1">

<span class="c4">Aprovação</span>

</td>

</tr>

<tr class="c14">

<td class="c22" colspan="1" rowspan="1">

<span class="c5">1.0</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c5">06/11/2019</span>

</td>

<td class="c19" colspan="1" rowspan="1">

<span class="c5">Paulo Moura</span>

</td>

<td class="c16" colspan="1" rowspan="1">

<span class="c5">Criação do documento</span>

</td>

<td class="c28" colspan="1" rowspan="1">

<span class="c5">Felipe Ferreira / Alexandre Brandão</span>

</td>

</tr>

</tbody>

</table>

<span class="c5"></span>

* * *

<span class="c1"></span>

<span class="c1"></span>

<span class="c4">[VISÃO GERAL](#h.14mpx6a8znb7)</span><span class="c4">        </span><span class="c4">[1](#h.14mpx6a8znb7)</span>

<span class="c4">[OBJETIVOS](#h.oymnw3nlvwib)</span><span class="c4">        </span><span class="c4">[1](#h.oymnw3nlvwib)</span>

<span class="c4">[MARCOS](#h.yuf7adshwmab)</span><span class="c4">        </span><span class="c4">[1](#h.yuf7adshwmab)</span>

<span class="c4">[Versão 1.0](#h.2px4j8klgqkz)</span><span class="c4">        </span><span class="c4">[3](#h.2px4j8klgqkz)</span>

<span class="c4">[Diagrama](#h.on1yi9kt1d7f)</span><span class="c4">        </span><span class="c4">[4](#h.on1yi9kt1d7f)</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c5"></span>

<span class="c5"></span>

* * *

<span class="c5"></span>

# <span class="c12">Versão 1.0</span>

## <span class="c4">Nome do caso de uso</span>

<span>Integração de Agendas Adquirente e Registradora.</span>

## <span class="c4">Atores</span>

<span>Adquirente, Registradora</span>

## <span class="c4">Prioridade</span>

<span>Prioridade alta, a integração entre as Adquirentes e a Registradora faz parte do core da Registradora.</span>

## <span class="c4">Pré-Condições</span>

<span>API que vai receber a Agenda na Registradora deve estar operacional.</span>

## <span class="c4">Fluxo de eventos</span>

## <span class="c4">Fluxo principal</span>

<span class="c5">1\. Adquirente envia a Agenda, via SDK httpClient -> RegisterAgenda.</span>

<span class="c5">2.O SDK consome a API da Registradora passando a Agenda.</span>

<span class="c5">3.A Registradora grava e devolve a chave do registro gerado para o SDK.</span>

<span class="c5">4.O Adquirente recebe do SDK a chave do registro gravado na Registradora.</span>

## <span class="c4">Fluxos alternativos</span>

<span class="c5">Não se aplica.</span>

## <span class="c4">Fluxos de exceção</span>

<span>-API da Registradora está fora do ar: <descrever qual procedimento?></span>

## <span class="c4">Pós-Condições</span>

<span>Não se aplica.</span>

## <span class="c4">Pontos de extensão</span>

<span class="c5">Adquirente poderá consumir do SDK o HealthCheck para testar a saúde da integração, verificando se a API da Registradora está operacional..</span>

## <span class="c4">Casos de uso incluídos</span>

<span class="c5">Não se aplica.</span>

## <span class="c4">Analistas</span>

*   <span class="c5">Jessica Dias</span>
*   <span class="c5">Claudio Parra</span>
*   <span>Thiago Odasaki</span>

<span class="c5"></span>

<span class="c5"></span>

## <span class="c1">Diagrama</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 341.33px;">![](images/image1.png)</span>

# <span class="c12"></span>

<span class="c5"></span>

<span class="c5"></span>

<span class="c5"></span>