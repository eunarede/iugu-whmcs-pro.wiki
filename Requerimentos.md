## Versão e ambiente

* PHP 5.4 ou superior
* WHMCS 6.x ou superior
* Curl habilitado no servidor

## Usuário para a API interna do WHMCS

Por questões de segurança, este módulo necessita que um usuário seja criado especificamente para acesso a API interna do WHMCS. Veja na [instalação](instalacao) os passos e configurações necessárias.

## Campo para CPF/CNPJ

É necessário a utilização de um campo personalizado no WHMCS para o CPF/CNPJ do cliente a ser cadastrado na Iugu. Este campo é obrigatório devido as alterações nas regras de emissão dos boletos bancários. COnfigure no portal de pagamento o respectivo campo (ex.: **customfields2**)


Recomendamos a alteração da tradução deste campo para que seu cliente informe seu número residencial corretamente. Vocẽ poderá encontrar uma versão da tradução original do WHMCS atualizada e adapatada em [https://github.com/andrekutianski/Traducao-WHMCS-7-Portugues-Brasil](https://github.com/andrekutianski/Traducao-WHMCS-7-Portugues-Brasil)
