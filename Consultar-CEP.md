# WebmaniaResponseDTO.class
A resposta é no formato de JSON e o Java recebe em forma de String, então é necessário uma classe DTO com os atributos que vamos receber para fazer o parse:
```java
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class WebmaniaResponseDTO {

      private String endereco;
      private String bairro;
      private String cidade;
      private String uf;
      private String cep;
      private String ibge;

}
```

# CepService.class
Primeiramente temos que ter uma constante para usar o nosso link disponibilizado pela Webmania, nela vamos substituir a numeração do CEP por `%s` para que seja substituído como parâmetro.

```java
import dev.otthon.cep.dtos.WebmaniaResponseDTO;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;

@Service
public class CepService {

    private static final String URL_TEMPLATE = "https://webmaniabr.com/api/1/cep/%s/?app_key=SR0jnSwM1MjOPn8Ur198TbUrwtXwHxqO&app_secret=zCgcOpr0izDju8MAPFgRPJnXcGk5AKr2pUiTIo1G57L3G1PF";

    public WebmaniaResponseDTO getAdressByCep(String cep) {
        String url = String.format(URL_TEMPLATE, cep);
        RestTemplate restTemplate = new RestTemplate();
        WebmaniaResponseDTO response = restTemplate.getForObject(url, WebmaniaResponseDTO.class);
        return response;
    }

}
```
# Debug no Controller
Ao passar o JSON quando for cadastrar um customer, podemos verificar se os dados do CEP estão vindo.
```java
private final CustomerService customerService;
private final CepService cepService;

@PostMapping("/customer")
public ResponseEntity<CustomerDTO> createCustomer(@RequestBody CustomerDTO customerDTO) {

// Verificando se os dados do endereço estão vindo na consulta do CEP cadastrado
System.out.println(cepService.getAdressByCep(customerDTO.getAddresses().get(0).getPostalCode()));

customerDTO = customerService.insertCustomer(customerDTO);
URI uri = ServletUriComponentsBuilder
          .fromCurrentRequest()
          .path("/{id}")
          .buildAndExpand(customerDTO.getId())
          .toUri();
    return ResponseEntity.created(uri).body(customerDTO);
}
```