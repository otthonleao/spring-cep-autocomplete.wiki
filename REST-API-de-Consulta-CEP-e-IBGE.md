A REST API da [Webmania](https://webmaniabr.com/docs/rest-api-cep-ibge/) possui 300 consultas por mês de forma gratuita, segura e atualizada em tempo real, para **Consulta de CEP e IBGE diretamente nos Correios**. Perfeito para preenchimento automático de formulários e validar endereços através do CEP.

Todas as solicitações na API devem ser realizadas em ambiente criptografado HTTPS através da URL `https://webmaniabr.com/api/`.

O prefixo `/1/` indica que atualmente nós estamos utilizando a versão 1.0 da API.

| HTTP | URL | Função |
|------|----------|----------|
| GET | /1/cep | Consulta de CEP|
| GET | /1/cep/requests | Consultar requisições e limites |

## Autenticação
É necessário solicitar as credenciais `app_key` e `app_secret` disponível em um formulário da documentação da [Webmania](https://webmaniabr.com/docs/rest-api-cep-ibge/).

## Recebimento das Credenciais
Ao receber o email, haverá o link com o primeiro teste. Ao abrir o link o `app_key` e o `app_secret` estará na query params: `https://webmaniabr.com/api/1/cep/05426-100/app_key=XaXaXaXaXa&app_secret=YzYzYzYzY`. 

No corpo estará o exemplo em JSON do CEP que foi consultado.
```JSON
{
  "endereco": "Avenida Brigadeiro Faria Lima",
  "bairro": "Pinheiros",
  "cidade": "São Paulo",
  "uf": "SP",
  "cep": "05426100",
  "ibge": "3550308"
}
```