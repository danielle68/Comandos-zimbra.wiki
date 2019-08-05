Welcome to the Comandos-zimbra wiki!

Removendo carriage return and line feed pairs »

Atualizar o certificado SSL no ZIMBRA



Bem,

Quem usa  versão OPEN SOURCE já deve ter se deparado com  a seguinte situação.

Versão do ZIMBRA onde foi feito o procedimento.

ZCS 7.2

 

Derrepente todos os usuários que usam Outlook ou outro clinte de email não conseguem mais se autenticar no ZIMBRA.

1 – Primeiramente verificamos se não há nenhum serviço do ZIMBRA parado.

R= Bem , todos os serviços estão UP .

2 – Entramos no console ADM  e verificamos o ítem CERTIFICADOS e verificamos a data de expiração.

R= Aí está meu problema  verificando as data vi que meu  CERTIFICADO EXPIROU.

 

Vamos atualizar nosso certificado de forma simples e ráida por  mais um ano.

Como ROOT execute os seguintes comando.

# /opt/zimbra/bin/zmcertmgr createca -new
# /opt/zimbra/bin/zmcertmgr createcrt -new -days 365
# /opt/zimbra/bin/zmcertmgr deploycrt self
# /opt/zimbra/bin/zmcertmgr deployca

 

Conferindo as novas datas do certificado.

# /opt/zimbra/bin/zmcertmgr viewdeployedcrt