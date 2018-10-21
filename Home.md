# VLR実装解説
## OptiXの簡単なおさらい
まず大元としてoptix::Contextがあり、名前の通りOptiXのコンテキストを管理する。後述のOptiXオブジェクトはすべてoptix::Contextを経由して生成される。

### 物体の定義
シーン中の各物体の見た目をコントロールするためのOptiXオブジェクトとしては次のものが挙げられる。
* **optix::Geometry**  
  Intersection / Bounding Box Program (後述) (とそこから読まれる頂点バッファーやインデックスバッファー)を関連付けることで物体の形状を定義する。
* **optix::Material**  
  Closest Hit / Any Hit Program (後述)を関連付ける。
* **optix::GeometryInstance**  
  ひとつのoptix::Geometryと複数のoptix::Materialを関連付ける。

### プログラム
OptiXではユーザーがいくつかの種類のプログラムを記述することでレンダラーを作り上げる。
* **Ray Generation**  
  レイの生成を行う。ここからrtTrace()を呼ぶことで後述のClosest Hit Programなどが起動されていくためエントリーポイントとして考えられる。optix::Contextには複数のエントリーポイントを作ることができる。
* **Exception**  
  プログラム実行中に例外が起きた場合は処理が中断されてException Programが呼ばれる。Ray Generation Programとともにエントリーポイントごとに設定できる。
* **Closest Hit**  
  レイを飛ばしたときに最も近くにある衝突点で起動される。シェーディングは主にここに記述することになる。  
  OptiXではレイの種類を任意の数設定できて、レイの種類ごとに設定する。
* **Any Hit**  
  Closest Hit Programが起動されるまでの過程において、レイが物体と交差するたび何度も起動される。アルファテストなどはここで行う。レイの種類ごとに設定する。
* **Miss**  
  レイトレース時になんの物体にもヒットしなかった場合に起動される。レイの種類ごとに設定する。
* **Intersection**  
  レイと物体の衝突判定を記述する。プリミティブインデックスが取得できるため、例えば三角形メッシュでは処理すべき三角形を特定できる。
* **Bounding Box**  
  物体を構成するプリミティブごとのBoudning Box (AABB)を計算する。
* **Selector Visit**  
  後述のシーングラフをトラバース中に動的にメッシュのLOD選択などを行う際に記述する。
* **Callable**  
  任意のプログラム中から呼ぶことのできるプログラムで目的も任意。実質関数ポインター。

### シーングラフ
前述のoptix::GeometryInstanceをまとめあげてシーングラフを構成できる。
* **optix::GeometryGroup**  
  お互いの相対的な位置関係が不変と考えられるGeometryInstanceを複数個登録する。OptiXはGeometryGroupに対してレイと物体との衝突判定を高速化するための加速機構(BVHなど)を計算する。
* **optix::Group**  
  GeometryGroup, Group, Transform, Selectorを子として複数個登録する。OptiXはGroupに対しても加速機構を計算する。
* **optix::Transform**  
  GeometryGroup, Group, Transform, Selectorを子としてひとつ登録する。シーン中の物体の移動・回転はTransformの値の変化を通じて実現される。  
  Transformを変化させた場合には上位の階層にあるGroupの加速機構の再計算をOptiXに対して指示する必要がある。
* **optix::Selector**  
  GeometryGroup, Group, Transform, Selectorを子として複数個登録する。前述のSelector Visit Programと合わせて物体のLOD選択を実現する。

### 変数・バッファーのバインドとスコープ
プログラム実行中に参照するバッファーやテクスチャー、変数をプログラム自身やシーングラフを構成するOptiXオブジェクトにバインドすることできる。またプログラム中の同じ変数やバッファーに対して複数のスコープでバインドを行うことできる。参照の優先順位は以下のようになっている。 

| Program | 1 | 2 | 3 | 4 |
| ---- | ---- | ---- | ---- | ---- |
| Closest Hit / Any Hit | Program | GeometryInstance | Material | Context |
| Intersection / Bounding Box | Program | GeometryInstance | Material | Context |
| Ray Generation / Exception / Miss | Program | Context |
| Selector Visit | Program | Node |