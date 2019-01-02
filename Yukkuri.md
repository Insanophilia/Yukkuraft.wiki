# ゆっくりについて

## 構想・挙動等

ゆっくりをマインクラフトの世界に発生させる。  
ゆっくりの扱いは動物系のエンティティと同等とする。  
昔に同種のMODの作成を試みた際にはスライムをベースにぺったんぺったん  
と移動するゆっくりの開発を試みた。  
現在のバージョンのマインクラフトではウサギのエンティティが追加されており、  
私のイメージするゆっくりの挙動に比較的一致する、  
よってウサギのエンティティをベースにゆっくりの開発を行う。  

## やること／やったこと
- [x] アイテム追加　砂糖の塊（無機能）
- [x] ブロック追加　砂糖ブロック（無機能）
- [x] レシピ追加　砂糖の塊 -> 砂糖 -> 砂糖ブロック
- [x] アイテム追加　餡子（食べ物）
- [x] アイテム追加　お飾り（燃料）（EventHandler）
- [x] エンティティ追加　ゆっくり魔理沙
- [x] エンティティ追加　ゆっくり霊夢
- [x] AI追加　ゆっくり用繁殖AI（両親の種族を一匹ずつ出産する）
- [x] ドロップ設定　ゆっくりのドロップを設定（LootTable）
- [x] ゆっくりは水に濡れることでダメージを受ける。
- [ ] ゆっくりは飢餓でダメージを受ける。
- [ ] タイルエンティティ追加　ゆっくり魔理沙（TESR）
- [ ] タイルエンティティ追加　ゆっくり霊夢（TESR）
- [ ] ゆっくりの自動養殖用ブロックの追加
- [ ] ゆっくりの自動屠殺用ブロックの追加
- [ ] ゆっくりに超レアドロップを追加

## クラス継承関係  
net.minecraft.entity.Entity  
net.minecraft.entity.EntityLivingBase  
net.minecraft.entity.EntityLiving  
net.minecraft.entity.EntityCreature  
net.minecraft.entity.EntityAgeable  
net.minecraft.entity.passive.EntityAnimal  
jp.co.yukkuraft.entity.EntityYukkuri  



