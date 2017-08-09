Passos para a instalação, documentação em desenvolvimento.

## 1 - Ative o módulo addon

O Iugu para WHMCS requer a ativação do módulo addon que acompanha este módulo. Este addon é responsável por gerar as tabelas necessárias no banco de dados para registro das cobranças e clientes.

Vá para **Opções** >> **Módulos Addons** e ative o módulo **Iugu**.

![](imgs/2-ativar-modulo-addon-whmcs-iugu.png)

Após a ativação do módulo, acesse sua configuração e prencha os campos:

* Número da Conta Iugu: encontre seu número de conta Iugu em **Administração** >> **Configurações da conta**
* Token da API Iugu: insira seu token ou gere um para o WHMCS

![](imgs/3-token-iugu.png)

> Utilize um Token da versão LIVE para o ambiente de produção e TEST para ambiente de homologação

## 2 - Configure o portal de pagamento

### - Configureando o campo documento CPF/CNPJ

Para que seja possível a geração de boletos no Iugu é necessário o registro do CPF. Este campo deverá ser configurado com o valor do atributo __id__ do campo personalizado para cliente.
