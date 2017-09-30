Esta página guarda um tutorial (atualizado, sempre que possível) sobre como instalar e configurar o ambiente e as ferramentas de desenvolvimento necessárias para uma construção (build) bem-sucedida do LASO no Windows.

Para construir o LIBRASOffice no Windows utilizamos o "lode" (acrônimo de LibreOffice Development Environment), que automatiza uma série de tarefas necessárias para obtermos executáveis do LibreOffice para Windows.
Da página oficial o lode "é um projeto que ajuda você a configurar um ambiente base para construir o LibreOffice.
O objetivo é simplificar a configuração das dependências e ferramentas necessárias para construir o LibreOffice. Isso visa obter novos desenvolvedores de forma rápida e também ajudar a configurar os escravos tinderbox e jenkins.
* lode é destinado a funcionar bem para construções no branch master. Atualmente, isso é LibreOffice 5.4 e superior. *"

Esta página oficial apresenta um bom tutorial (em inglês) para instalar e inicializar o lode, tópico "Getting Started":

<https://wiki.documentfoundation.org/Development/lode>

Pré-requisitos:
Visual Studio 2015 (pode ser a Community Edition) vs2015.3.com_enu.iso 

<https://download.microsoft.com/download/b/e/d/bedddfc4-55f4-4748-90a8-ffe38a40e89f/vs2015.3.com_enu.iso?ranMID=24542&ranEAID=TnL5HPStwNw&ranSiteID=TnL5HPStwNw-PIIgaKBUbcLhzORUwJi.HQ&tduid=(c0514cb88e53ffa78487a4399fb8fc7b)(256380)(2459594)(TnL5HPStwNw-PIIgaKBUbcLhzORUwJi.HQ)()>


32-bit Java Development Kit (JDK) jdk-8u111-windows-i586.exe ou mais novo 

<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

Após seguir o todos os passos do tutorial, teremos os executáveis da última versão de desenvolvimento do LibreOffice disponíveis em algum sub-diretório do diretório core (geralmente core/instdir/program/).

A partir deste momento, estamos prontos para construir o LIBRASOffice para Windows.
Digite os seguintes comandos no terminal Cygwin, dentro do diretório ~/lode/dev/:

     git clone https://github.com/jeliascosta/LASOBack.git
     cd LASOBack
     cp autogen.input.windows autogen.input
     ./autogen.sh


