Para realizar a exclusão de um cartão deve ser feito uma requisição para api como mostrado nos passos abaixo:
#### Implementar a interface DeleteCreditCardCallBack

```java
public class DeleteActivity extends AppCompatActivity implements DeleteCreditCardCallback{

} 
```

#### Adicionar os 3 métodos da interface

Método | Parâmetro | Status Code
--- | --- | ---
responseSuccess | CreditCardDeleteResponse| 200 -202
clientError | ClientErrorWrapper | 400 - 404
genericError | Throwable | 500 - XXX
Exemplo:
```java
@Override
    public void onSuccess(CreditCardDeleteResponse response) {
       
    }

    @Override
    public void responseServerError(CreditCardDeleteResponse object, Response<CreditCardDeleteResponse> response) {
      
    }

    @Override
    public void onError(Throwable t) {
       
    } 
```

#### Realizando a chamada da API
Para realizar a chamada da api, você deve informar o id do cartão que deseja excluir

```java
 new CreditCardServiceLayer(this).delete(idCard, this );
```
>  new CreditCardServiceLayer(SEU_CONTEXT).delete(ID_CARD_A_SER_DELETADO, DELETE_CREDIT_CARD_CALLBACK_INTERFACE);

Ao realizar essa chamada, será exibido um `Dialog` com a mensagem **Deletando cartão..**. Caso você não queira que a SDK exiba essa mensagem, você pode rodar toda a chamada em background da seguinte forma:

```java
new CreditCardServiceLayer(this, true).delete(idCard,this); 
```

ou

```java
CreditCardServiceLayer cardLayer = new CreditCardServiceLayer(this);
cardLayer.disableFeedback();
cardLayer.delete(idCard,this);
```
#### Acessando returno da exclusão do cartão

O objeto **response** no onSuccess retorna as informações referentes ao cartão deletado
```java
public void onSuccess(CreditCardDeleteResponse response) {
       response.getBillingAddress();
       response.getBrand();
       response.getDeletedAt();
       //.
       //.
       //.

    }
```