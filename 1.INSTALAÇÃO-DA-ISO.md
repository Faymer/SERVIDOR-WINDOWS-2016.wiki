# Instalação e Configuração da ISO

Usaremos o Windows Server 2016 como servidor, e a imagem será baixada do site oficial da Microsoft.

![Captura de tela 2024-05-13 214830](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/b06e5358-1157-4f04-837f-116057fae9e5)

Instalaremos a ISO utilizando o software de virtualização Oracle VM VirtualBox versão 7.0.4. Siga os passos para instalação e configuração:

1. **Criar uma Nova Máquina Virtual:**
Abra o Oracle VM VirtualBox e clique em "Novo" para criar uma nova máquina virtual.
   ![Captura de tela 2024-05-13 220412](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/b8de2685-fdcf-4cee-b726-9b69f92534c8)
   

2. **Selecionar a Imagem ISO:**
   - Escolha o caminho da imagem ISO que será utilizada.
   
![Captura de tela 2024-06-12 093926](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/afe1df07-d8f1-41b2-a1d8-aba4ef5fd9c8)


3. **Configurações Iniciais:**
   - Deixe a janela seguinte como está e clique em "Próximo".
   
![Captura de tela 2024-05-14 130012](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/deee65bf-c2cc-4f29-b7d9-d620a65af24d)


4. **Configuração de Recursos:**
   - Selecione a quantidade de núcleos do processador e memória RAM. Recomenda-se não ultrapassar metade da RAM disponível no seu computador. No meu caso, configurei 2GB de RAM e 2 núcleos do processador.
   
![Captura de tela 2024-05-13 225320](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/6d0b0489-a514-4753-a408-356d72901aaf)


5. **Espaço em Disco:**
   - Escolha a quantidade de espaço em disco. Neste exemplo, aloquei 50GB.
   
![Captura de tela 2024-05-14 130506](https://github.com/Faymer/SERVIDOR-WINDOWS-2016/assets/101368954/dcbae83a-d9ec-4406-b5b6-f9f90b954c46)


Depois de configurar, um sumário das configurações será exibido. Clique em "Finalizar". Agora iniciaremos a máquina virtual.

### Iniciar a Instalação do Windows Server

1. **Tela Inicial de Configuração:**
   - A primeira tela que aparecerá será conforme a imagem abaixo. Selecione as opções desejadas e clique em "Next".
   
   ![INSTALACAO01](https://github.com/pedrogabriel2002/winserver2016/assets/71792990/b2730ebf-281b-4133-9ce2-a18498cce29b)

2. **Escolher Versão do Windows Server:**
   - Para este projeto, utilizaremos a segunda opção: "Windows Server 2016 Standard Evaluation (Desktop Experience)".
   
   ![INSTALACAO02](https://github.com/pedrogabriel2002/winserver2016/assets/71792990/4626662f-fa63-4b85-8571-3b162d45d786)

3. **Aceitar Termos de Uso:**
   - Na próxima janela, aceite os termos de uso e clique em "Next". Em seguida, selecione "Custom: Install Windows only (advanced)".
   
   ![INSTALACAO03](https://github.com/pedrogabriel2002/winserver2016/assets/71792990/1ebf4a3f-5eae-46e6-a517-a201966d620f)

4. **Iniciar a Instalação:**
   - O processo de instalação do Windows Server começará. Aguarde a instalação ser concluída.
   
   ![INSTALACAO04](https://github.com/pedrogabriel2002/winserver2016/assets/71792990/5850692f-19a3-41ba-ab04-8147b87c5715)

5. **Configurar Senha de Administrador:**
   - Nesta tela, crie uma senha para o Administrador.
   
   ![INSTALACAO05](https://github.com/pedrogabriel2002/winserver2016/assets/71792990/18e6e1ab-d98b-4d50-8435-a91f34217e10)

6. **Configurar Conexão de Rede:**
   - Permita a conexão em rede clicando em "Yes".
   
   ![INSTALACAO06](https://github.com/pedrogabriel2002/winserver2016/assets/71792990/79d36f53-45d9-4e14-b3c9-74d7bb3a6ba3)

