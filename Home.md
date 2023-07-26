Welcome to the etrobo_ctrl wiki!

ubuntuなら下記手順で動かせると思います。

1. パッケージインストール
```
$ sudo apt-get install libgrpc++-dev protobuf-compiler-grpc python3-grpcio python3-grpc-tools python3-tk
```

2. protobufのビルド
```
$ ./etrobo_grpc.sh
```

3. サーバのビルド
```
$ make
```

4. サーバーの起動
```
$ ./server
```

5. コントローラの起動
```
$ python3 main.py
```
