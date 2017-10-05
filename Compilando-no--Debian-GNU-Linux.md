**1. Instale o software necessário**

O comando a seguir instalará o Git, CMake, um compilador e as bibliotecas usadas pelo servidor Otxserver-New.

Git será usado para baixar o código-fonte, e o CMake será usado para gerar os arquivos de compilação.

apt-get install git cmake build-essential liblua5.2-dev libgmp3-dev libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libpugixml-dev

Substitua libmysqlclient-dev por libmariadbclient-dev no Debian 9 e acima.

**2. Baixe o código-fonte**

$ git clone - recursivo https://github.com/Crock-Linux/otxserver.git

**3. Gerar os arquivos de compilação**

$ cd Otxserver-New-master
$ mkdir build && cd build
$ cmake ..

**4. Construir**

$ make