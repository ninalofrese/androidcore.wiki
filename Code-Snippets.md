### Adicionar o botão de voltar em uma tela

```
//Adicionar no onCreate()

//Insere o botão no ActionBar
if (getSupportActionBar() != null) {
    getSupportActionBar().setDisplayHomeAsUpEnabled(true);
}

//fora do onCreate(), sobrescrever o método onSupportNavigateUp() para colocar a ação no botão
@Override
public boolean onSupportNavigateUp() {
    finish();
    return true;
}
```

### Mascarar número de cartão de crédito

```
public static String maskCardNumber(String cardNumber, String mask) {

    int index = 0;
    StringBuilder maskedNumber = new StringBuilder();
    for (int i = 0; i < mask.length(); i++) {
        char c = mask.charAt(i);
        if (c == '#') {
            maskedNumber.append(cardNumber.charAt(index));
            index++;
        } else if (c == 'x') {
            maskedNumber.append(c);
            index++;
        } else {
            maskedNumber.append(c);
        }
    }

    return maskedNumber.toString();
}

//CHAMADA
maskCardNumber("1234567890123456", "#### **** **** ####")
```

- [Formatar o campo conforme o usuário digita](https://stackoverflow.com/questions/11790102/format-credit-card-in-edit-text-in-android)