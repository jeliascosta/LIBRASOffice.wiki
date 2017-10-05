Esta página guarda um tutorial (atualizado, sempre que possível) sobre como instalar e configurar o ambiente e as ferramentas de desenvolvimento necessárias para uma construção (build) bem-sucedida do LASO no Windows.

Para construir o LIBRASOffice no Windows utilizamos o "lode" (acrônimo de LibreOffice Development Environment), que automatiza uma série de tarefas necessárias para obtermos executáveis do LibreOffice para Windows.
Da página oficial o lode "é um projeto que ajuda você a configurar um ambiente base para construir o LibreOffice.
O objetivo é simplificar a configuração das dependências e ferramentas necessárias para construir o LibreOffice. Isso visa obter novos desenvolvedores de forma rápida e também ajudar a configurar os escravos tinderbox e jenkins.
* lode é destinado a funcionar bem para construções no branch master. Atualmente, isso é LibreOffice 5.4 e superior. *"

Esta página oficial apresenta um bom tutorial (em inglês) para instalar e inicializar o lode, tópico "Getting Started":

<https://wiki.documentfoundation.org/Development/lode>

Pré-requisitos:
Visual Studio 2013 Update 5 (pode ser a gratuita Community Edition) vs2013.5_ce_enu.iso

<http://download.microsoft.com/download/A/A/D/AAD1AA11-FF9A-4B3C-8601-054E89260B78/vs2013.5_ce_enu.iso>

32-bit Java Development Kit (JDK) jdk-8u111-windows-i586.exe ou mais novo 

<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

Após seguir o todos os passos do tutorial, teremos os executáveis da última versão de desenvolvimento do LibreOffice disponíveis em algum sub-diretório do diretório core (geralmente core/instdir/program/).

A partir deste momento, estamos prontos para construir o LIBRASOffice para Windows.
Digite os seguintes comandos no terminal Cygwin, dentro do diretório ~/lode/dev/:

     git clone https://github.com/jeliascosta/LASOBack.git
     cd LASOBack
     cp autogen.input.windows autogen.input
     ./autogen.sh
     make -k



