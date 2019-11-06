Crie uma pasta ssl-monitoring dentro de /etc/zabbix/
copie esse scritp para essa pasta criada
altere o script no parametro -connect para o endereço do dominio seu.

Edite o Arquivo /etc/zabbix/zabbix_agentd.conf
Coloque essa linha no final do arquivo 
UserParameter=certificado,/etc/zabbix/script_ssl/Verifica_date_ssl.sh
Mude o dono do arquivo para o usuario zabbix e coloque permissão de execução no aquivo

Abra a interface Web do zabbix
Va nas configurações > Hosts >  zabbix Server e clique em Itens e crie um novo item conforme imagem abaixo.

![](https://uploaddeimagens.com.br/imagens/captura_de_tela_em_2019-11-06_14-42-33-png)

Apos realizar esses passoas zabbix ja ira começar a monitorar os dias restantes para vencer seu certificado, depois so criar as triggers para envio de alertas para os admins