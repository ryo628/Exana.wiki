1.  リポジトリトップで  
```
$ source init.sh
```  
  
2.  DynamoRIOによるmemory trace dump fileの作成
```
$ bash runmem.sh $目的のプログラム$
```  
  
これによってカレントにログファイルのが作成される。
```
$ ls
build           COPYRIGHT  init.sh  LICENSE                         README.md  src
CMakeLists.txt  dynamorio  lib      memtrace.a.out.427252.0000.log  runmem.sh 
```
  

3.  Exanaによるキャッシュトレースを行う
```
$ build/src/Exana -o c2sim -c full -f $さっきのログファイル$
```
  
なお、-c オプションで"full"を指定するとフルアソシアティブキャッシュでのトレース、  
"set"を指定するとセットアソシアティブでのトレースを行う。