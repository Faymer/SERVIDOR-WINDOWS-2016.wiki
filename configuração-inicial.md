

Neste guia, abordaremos os primeiros passos ao iniciar o servidor pela primeira vez e as configurações recomendadas para um servidor Windows, como trocar o nome do servidor e configurar um IP fixo.

### Trocar o Nome do Servidor

1. **Acesse o Server Manager:**
   - Clique no ícone do Windows no canto inferior esquerdo e selecione **Server Manager**.

  ![Captura de tela 2024-06-12 173023](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/6308ecee-a76a-4484-93dc-8bf54f075b7f)

2. **Alterar o Nome do Servidor:**
   - Na barra lateral direita, clique em **Local Server**.

   
![Captura de tela 2024-06-12 173120](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/c8e8e042-3085-49b2-b6f4-cc66c4c0a27a)


3. **Modificar o Nome do Computador:**
   - Clique no nome do computador ao lado de **Computer Name**.

   ![Captura de tela 2024-06-12 173216](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/644ce6d4-4b7a-40a7-b66d-6268bc4670ea)

4. **Alterar Nome do Computador:**
   - Na nova janela que se abrir, clique em **Change**.

 ![Captura de tela 2024-06-12 173249](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/e4491e7d-13de-45eb-badf-868120fc33d6)

5. **Definir Novo Nome:**
   - Em **Computer Name**, insira o novo nome do servidor. Neste exemplo, usaremos **ServerIFMACC001** e clique em **OK**.

![Captura de tela 2024-06-12 173358](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/fae6ec88-0dca-41d7-9319-8451ee4a1e5b)


# Adicionando IP estático no servidor

###  Para configurarmos o IP estático no servidor iremos nas configurações do adaptador de rede.

![Captura de tela 2024-06-12 173523](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/12d8a384-71a2-4035-96f5-ff6f01875e9d)

###  Alteraremos a propriedade desta conexão de rede do adaptador.

![Captura de tela 2024-06-12 173628](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/76d95dd9-6d38-4b1d-bce0-6819e963cc6e)

###  Definiremos um IP estático e também defini como DNS primário o próprio IP da máquina para que ela seja cliente dela mesmo e assim a infraestrutura esteja fechado.

![Captura de tela 2024-06-12 180500](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/32518a4a-ccbd-446a-85aa-fe68b8a6ccb6)


###  Seguindo esses passos, seu servidor Windows estará configurado com um novo nome e um IP estático, pronto para uso em sua rede.