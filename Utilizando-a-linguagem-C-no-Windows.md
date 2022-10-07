> # Visual Studio Code com compilador MinGW e acesso ao GitHub
>
> A primera parte deste documento exemplifica a instalação do compilador para C/C++ com o MinGW (compatível com o Code::Blocks) e a segunda apresenta a instalação e configuração da aplicação necessária para abrir repositórios do GitHub.
> ***
>> ## 1. Instalando o compilador
>> ### 1.1. Download do arquivo e instalação:
>> Baixe o arquivo compactado do [MinGW](https://drive.google.com/drive/u/1/folders/1SCv-SNlJsqjDC43UD2p63j9Nrd9V7usi) e faça a extração em qualquer diretório do computador. O recomnedável, porém, é descompactá-lo em uma pasta dedicada, geralmente chamada de MinGW - como na imagem abaixo - dentro do disco **"C:\"**. Exemplo do diretório:
>> <br><br>![pasta Mingw](https://user-images.githubusercontent.com/107020621/184470807-168fa5ed-3224-4676-8605-f184bc585dee.png)
>> ***
>> ### 1.1.1. Editando as variáveis de ambiente
>> Após realizar as etapas anteriores, é necessário incluir o diretório do executável do compilador no ambiente **"Path"** do Windows, que permite que outros aplicativos, como o VSCode achem os arquivos necessários. Para isso, vá na barra de pesquisas do Windows e digite **"Variáveis"** e selecione a opção **"Editar as variáveis de ambiente do sistema"**, como na imagem abaixo:
>> <br><br>![barra de pesquisa](https://user-images.githubusercontent.com/107020621/184470906-a073150b-8e03-4d56-b2a7-ff424c82145e.png)
>> <br><br> Ao abrir o menu, selecione **"variávies de ambiente"**:
>> <br><br>![Menu env var 1](https://user-images.githubusercontent.com/107020621/184470930-93c4d59b-8ed8-42b9-b5e6-b15c85761a1b.png)
>> <br><br> Em seguida, selecione a opção **"Path"** e clique em **"Editar"**:
>> <br><br>![Menu env var 2](https://user-images.githubusercontent.com/107020621/184470989-51fe5b33-4d28-4f7b-adfd-a8dc546bef07.png)
>> <br><br> Clique em novo e adicione o caminho da pasta **"bin"** do compilador. (Caso tenha seguido os passos à risca, este caminho deve ser `C:\MinGW\mingw64\bin`
>> <br><br>![Menu env var 3](https://user-images.githubusercontent.com/107020621/184471016-09eb7fb0-5406-4d8f-a532-4f2993ebe006.png)
>> <br><br> Após realizar essas configurações, presisone OK para todos os menus abertos. Para confeir se o compilador foi instalado corretamente, pressione as teclas **"Windows + R"**, digite **"cmd"** no Executar e subsequentemente escreva o comando `gcc --version`. Caso tudo tenha corrido certo, deverá aparecer a seguinte mensagem:
>> <br><br>![gcc --version](https://user-images.githubusercontent.com/107020621/184471070-f2c9f6d0-1445-46a1-b03c-4bb51e9607c2.png)
>> ***
>> Para executar os códigos em C diretamente pelo VSCode com a tecla **F6**, instale a extensão **"C/C++ Compile Run"** através do menu lateral das extensões.
>> <br><br>![Extensao vscode](https://user-images.githubusercontent.com/107020621/184471027-63d1b719-0004-4a91-9d5f-c96b012ad42d.png)
>> <br><br><br>  
>> ***
>> <br><br>
>> ## 2. Instalando o Git:
>> Baixe o instalador do [Git](https://drive.google.com/drive/u/1/folders/1mBJZnLwhu6QP0ArViZDn69He67f0NEIf) e prossiga sem alterar a maioria das opções - a não ser que saiba o que está fazendo -, apertando o botão **"Next"**. 
>> <br><br>![git pg1](https://user-images.githubusercontent.com/107020621/184471132-34237a91-ed61-4557-b123-bc508b7d74e0.png)
>> <br><br>
>> Na quinta página da instalação, caso queira, altere o aplicativo padrão para o VSCode.
>> <br><br>![git pg5](https://user-images.githubusercontent.com/107020621/184471155-b246d9d7-8702-47ad-a852-e615d8a2f97d.png)
>> <br><br>
>> Não é necessário deixar marcadas as opções no fim da instalação, mas mantê-las marcadas não afetam a instalação negativamente. 
>> <br><br>![git lstpg](https://user-images.githubusercontent.com/107020621/184471178-1ddab93c-5afb-48bd-ac1a-3f4d9280e974.png)
>> ### 2.1. Configurar o Git
>> Mais uma vez, abra o menu de **"Executar"** com as teclas **"Windows + R"**, digite **"cmd"** e, por fim, pressione **"Enter"**. 
>> <br><br>![executar](https://user-images.githubusercontent.com/107020621/184471195-43bd510d-be42-4cfc-8218-e6f0d62aae6f.png)
>> <br><br>
>> Para configurar as credenciais de identificação do Git, execute os comandos:
>> <br> `git config --global user.email "exemplo@exemplo.com"` - Altere o **"exemplo@exemplo.com"** para qualquer email que deseje, mantendo as aspas.
>> <br> `git config --global user.name "nome"` - Altere o **"nome"** para qualquer nome que deseje, mantendo as aspas.
>> <br><br>![comandos cmd](https://user-images.githubusercontent.com/107020621/184471246-03e7374f-a093-4bc3-8a0b-3d3a21c4370d.png)
>> <br><br><br>  
>> ***
>> <br><br>
>> ## 3. Configurando o VSCode:
>> Para acessar seus repositórios, na página inicial do IDE ou no menu de **"Controle do Código-Fonte"** - terceira opção de cima para baixo no menu lateral - clique no botão de clonar repositório:
>> <br><br>![Passo 1](https://user-images.githubusercontent.com/107020621/184471487-31da46a6-f6ab-4488-918e-e0f233d97f9e.png)
>> <br><br>
>> Clique em **"Clonar de GitHub"**;
>> <br><br>![Passo 2](https://user-images.githubusercontent.com/107020621/184471499-b08770f5-203b-46c9-bf68-fd1a1c92416b.png)
>> <br><br>
>> Pressione **"Permitir"**;
>> <br><br>![Passo 3](https://user-images.githubusercontent.com/107020621/184471501-a5dad9eb-3b09-4f90-9cce-a5ff42ed3f10.png)
>> <br><br>
>> Pressione **"Abrir"**;
>> <br><br>![Passo 4](https://user-images.githubusercontent.com/107020621/184471502-c8eb94eb-6fca-4329-93e1-4a1bc3aac0f7.png)
>> <br><br>
>> Acesse sua conta do GitHub;
>> <br><br>![Passo 5](https://user-images.githubusercontent.com/107020621/184471508-a04e32e0-533b-42b1-804c-c2d7ab0f73be.png)
>> <br><br>
>> Pressione **"Abrir"**;
>> <br><br>![Passo 6](https://user-images.githubusercontent.com/107020621/184471513-b37dc9eb-7c72-45f9-81ef-5f19ab996323.png)
>> <br><br>
>> Pressione **"Abrir"** novamente;
>> <br><br>![Passo 7](https://user-images.githubusercontent.com/107020621/184471515-6f661fd6-91bd-4386-b694-89d105460ccd.png)
>> <br><br>
>> Selecione o repositório desejado;
>> <br><br>![Passo 8](https://user-images.githubusercontent.com/107020621/184471518-14c3c381-4081-4890-bb76-f309e5f1ba3f.png)
>> <br><br>
>> Selecione um diretório para armazená-lo (qualquer diretório no computador);
>> <br><br>![Passo 9](https://user-images.githubusercontent.com/107020621/184471521-14303ebc-e230-4923-86c9-56ab6799ee2c.png)
>> <br><br>
>> no pop-up, pressione **"Sign in with your browser"**;
>> <br><br>![Passo 10](https://user-images.githubusercontent.com/107020621/184471524-7199b11d-a0f1-44ed-a14f-1db70978b9ea.png)
>> <br><br>
>> Pressione **"Abrir"** no diálogo inferior na tela;
>> <br><br>![Passo 11](https://user-images.githubusercontent.com/107020621/184471526-7bd3339a-44fc-48aa-9bd7-768348959556.png)
>> <br><br>
>> Finalmente, seu repositório pode ser acessado através do seu VSCode!
>> <br><br>![Passo 12](https://user-images.githubusercontent.com/107020621/184471457-f8375b4e-df72-4718-94cb-3bf798d278ec.png)






