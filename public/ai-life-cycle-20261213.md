---
title: 人生をコンテキスト化して、Claude Codeと人生サイクルを回す
tags:
  - ポエム
  - AI
  - ClaudeCode
private: false
updated_at: '2026-12-15T01:43:18+09:00'
id: 3c529abf24c985f180fe
organization_url_name: ap-com
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

目的や目標を定義し、挑戦することで、日常が意味を持ち、人生が豊かになると思っています。（ポエムタグ回収）  
一方で、目的・目標の定義、タスクブレイク、振り返りに膨大な時間がかかるため、もはや目標管理するのが目標みたいな状態になりがちです。(n敗)  

そのため、少しでも楽をするためにClaude Codeを人生の秘書として雇ってサイクルを回してみたら時間削減以外にも、文章化されたコンテキストがあることで壁打ちや振り返りの質向上にも繋がりました。  
全人類、Claude Codeと人生サイクルを回してコンテキストを蓄積しましょう。  

## Claude Codeと回している人生サイクル
目的は基本的に据え置きで、目標から振り返りまでを1週間単位のスプリントで回しています。  
目的や目標は人間に対する意見やレビュー、小目標から振り返りはClaude Codeにほぼお任せしています。  

![ai-life-cycle-allcycle.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/315113/0e14c5aa-6413-48fa-9959-173021c9d0ac.png)  

## 目的を共有認識として言語化してMarkdownにする
いきなりClaude Codeに「人生のサイクルを回して！」と頼んでも意図したとおりに動いてくれないので、目的を文章化し、人間とClaude Codeの共通認識を作ります。  
共通認識という軸があることでClaude Codeが軸に沿って目標や振り返りをしてくれますし、人間が軸からブレている場合は指摘もしてくれます。  
つまり、目的はコア文章なので、Claude Codeにお任せをせず、人間もClaude Codeも誤解なく隅々まで理解できる文章であることが理想です。  

因みに私はClaude Codeが読みやすいようにMarkdownで「ミッション／ビジョン／バリュー.md」を作成し、70行程度で書いています。  
元ネタは中学生の時にハマっていたjMatsuzaki氏のブログです。  

https://jmatsuzaki.com/archives/4872  

今はAIがあるので、流行りのプロンプトを入れて壁打ちしながら書いてみるのも良いですね。  

## Claude Codeと目標を決めてLinearで進捗管理する

Claude Code単体で複数の目標や進捗を管理すると抜け漏れが出たり、それを防ぐ工夫が多くなってしまうので、Linearを使用しています。  
なお、Linearへの接続には公式コネクタがおすすめです。  

https://claude.ai/directory/linear

管理方法は、Linearのプロジェクト > Issueの親子関係をそのまま、目標 > 小目標に当てはめて使っています。  

### 目標の管理
1週間以上かかる目標や長期間継続する目標は、Linearのプロジェクトとして管理しています。  
基本的には、1週間毎にClaude Codeと一緒に棚卸しして、目的文章や後述するフィードバックをもとにレビューしています。  

![ai-life-cycle-project.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/315113/0c925ba9-0481-4ce1-a520-db6ae7accb4b.png)

### 小目標の管理
基本的に、長期間目標は小目標に分解して達成感で定期的にドパらないと続かないので、Issueで管理しています。  
また、LinearにはCycleという週単位のサイクルでIssueを管理する機能があるので、小目標は大体1週間単位でIssue化することが多いです。  
小目標の分解方法としては、優先度の高い（orやりたい）目標をClaude Codeに伝えて区切りの良い単位で1〜2日で終わる作業感でIssue化してと頼んでいます。  

![ai-life-cycle-issue.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/315113/512ff54a-b68f-4649-8c60-0b383880da95.png)  

## TodoistとClaude Codeでタスクを管理する
Linearで設定した小目標を、1日単位のタスクに分解してTodoistに毎朝登録して貰っています。  
元々は小目標もタスクもLinearのIssueで管理していたのですが、それらを見分けるために属性を設定するのも面倒だし、人間がLinearを見た時にごちゃごちゃしすぎていると感じたので分離しました。

Claude Codeによって毎朝8時に消化するべきタスクが登録され、毎夜0時に消化出来なかったタスクをリスケします。  
また、リスケのタスク数によって毎朝のタスク登録数の調整や、全く消化されていない時にはメンケアモードが発動します。  

![ai-life-cycle-todo.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/315113/3f170a45-efc5-437d-a0c3-d82bda05b6ee.png)  

## Claude Codeと週次振り返り、フィードバックをする
### 振り返り
1週間のサイクル終わりには、Claude Codeと次のようなフローで1on1形式の振り返りをしています。  

- メンタルチェック
- 取り組んだ目標の振り返り
- KPTで取り組み姿勢の振り返り

振り返りの記録は、最終的にMarkdownファイルとして月ごとにClaude Codeが参照可能なコンテキストとして残しています。  

```
# 週次振り返り

## 1週目の振り返り
---
- mental
- 取り組み事項
- problem
- keep
- try

## 2週目の振り返り
...


```

### フィードバック
振り返りの後は、Claude Codeに今まで蓄積した人生のコンテキストと、考え方を与えてフィードバックをさせます。  
最近は面白いツイートが沢山流れてくるので、色々お試し中ですが、火力が高くて筋が通ったフィードバックが返ってくるので、気持ちがいいですね。  

https://x.com/thedankoe/status/2010751592346030461?a=LeeZYtUL8CDyjwTdYgg

https://x.com/thedankoe/status/2132159151375876178?a=8EtBetFCNJ-p3w8epn8

https://x.com/lunaL12U21N14A1/status/2132131948612956176?a=aSWynb7QRwOeu_PooZ0

https://x.com/TheChanges12/status/2131474153886962016?a=1DRwVCCPUI8QliDI7uo

フィードバックの記録も、最終的にMarkdownファイルとして月ごとにlaude Codeが参照可能なコンテキストとして残しています。  

```
# 週次フィードバック
 
## 1週目のフィードバック
---

## 2週目のフィードバック
...


```

これらの振り返りやフィードバックをもとに、また目標決めから繰り返していきます。  

## まとめ

- 人生には目的・目標が必要
- Claude Codeと人生のサイクルを回そう
- サイクルを回す過程でコンテキストも蓄積しよう
- 蓄積したコンテキストを人生改善に役立てよう


## おまけ

Claude Codeとの1on1ではメンタルチェックを最初の1ステップに持ってきているのは、意図的に感情を書き出すようにしているためです。  
社会における振り返りでは、感情を書き出すことはあまり良いとされませんが、個人の振り返りでは積極的に感情も書き出すべきです。  
感情を振り返ることで、自分が本当に求めているものや満たされる状態を理解できるようになり、これがそのまま次の目的・目標設定の最も重要なフィードバックの一部になります。  

あと、メンケアされるとなんか報われた気になるので、絶対やった方がいいです。  
最初これを言われた時は酒飲んでいたのもあって普通に泣きましたｗ  

![ai-life-cycle-1on1.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/315113/f7129bb3-eff5-40db-8c84-201d3d9b5ea2.png)
