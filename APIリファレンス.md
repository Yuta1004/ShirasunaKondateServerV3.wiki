# 目次
1. ステータスコード
1. エラーレスポンス
    1. エラーメッセージ
1. 情報取得
    1. 献立情報を取得する
    1. 献立検索リザルトを取得する **編集中**

# ステータスコード
| ステータスコード    | 説明                            |
|:----------------|:-------------------------------|
| 200 OK          | リクエストが成功しました              |
| 400 Bad Request | クエリストリングに問題があります        |
| 404 Not Found   | 要求された情報がサーバ上に存在しません |

# エラーレスポンス
エラー発生時には以下の形式のJSONレスポンスが返されます．  
  
| プロパティ | タイプ | 説明 |
|:----|:----|:----|
| code	| Number | ステータスコード．詳しくは，「ステータスコード」を参照してください |
| error | String | エラーメッセージ．詳しくは，「エラーメッセージ」を参照してください |

## エラーメッセージ
エラーJSONレスポンスの*error*プロパティに含まれる，エラーメッセージの詳細は以下の通りです．

| メッセージ | 説明 |
|:----|:----|
| Bad Request. Arguments is missing. | 必要なパラメータがクエリストリングに含まれていません |
| Bad Request. Argument value is incorrect. | パラメータの値が不正です．year/month/dateパラメータには整数型を指定してください． |
| Data is not registered. | 要求された日時の献立情報はサーバ上に存在しません |

# 情報取得
## 献立情報を取得する
### HTTPリクエスト
> [GET] https://nityc-nyuta.work/shirasuna_kondate_v3/get_kondate

### パラメータ
リクエストに使用することができるパラメータ一覧は以下の通りです．  
必須項目のパラメータを含めない場合，400エラーレスポンスが返されます．詳しくは「エラーレスポンス」を参照してください．

| パラメータ名 | 値 | 型 | 必須 |
|:----|:----|:----|:---:|
| year | 2015 ~ 2018 | 整数 | ◎ |
| month | 1 ~ 12 | 整数 | ◎ |
| day | 1 ~ 31 | 整数 | ◎ |
| ascii | True or False | 文字列 | |

- パラメータ *ascii* は開発者向けオプションです．Trueを指定するとascii，Falseを指定するとutf-8でエンコードされたJSONレスポンスが返されます．なお，デフォルトのエンコードはasciiであり，明示的にTrueを指定する必要はありません．

> **リクエスト例 1** <2018年10月4日の献立情報を取得する>  
> https://nityc-nyuta.work/shirasuna_kondate_v3/get_kondate?year=2018&month=10&day=4  
  
> **リクエスト例 2** <2018年10月4日の献立情報を取得する utf-8エンコード>  
> https://nityc-nyuta.work/shirasuna_kondate_v3/get_kondate?year=2018&month=10&day=4&ascii=False  

### レスポンス
以下の形式のJSONレスポンスが返されます．  
  
| プロパティ | タイプ | 説明 |
|:----|:----|:----|
| code	| Number | ステータスコード．詳しくは，「ステータスコード」を参照してください． |
| date | String | 日付を文字列型にしたもの．形式は**yyyyMMdd**です． |
| breakfast | Object | 朝食情報を含むオブジェクト．プロパティ*menu_list*と*nutritive_list*を含みます． |
| lunch | Object | 昼食情報を含むオブジェクト．プロパティ*menu_list*と*nutritive_list*を含みます． |
| dinner | Object | 夕食情報を含むオブジェクト．プロパティ*menu_list*と*nutritive_list*を含みます． |

朝食/昼食/夕食情報オブジェクトの詳細は以下の通りです．

| プロパティ | タイプ | 説明 |
|:----|:----|:----|
| menu_list | Array<String> | 献立情報　|
| nutritive_list | Object | 栄養情報を含むオブジェクト．プロパティの詳細は下表を参照してください． |

栄養情報オブジェクトの詳細は以下の通りです．

| プロパティ | タイプ | 説明 |
|:----|:----|:----|
| calorie | String | カロリー(kcal) |
| carbohydrate | String | タンパク質(g) |
| lipid | String | 脂質(g) |
| protein | String | 炭水化物(g) |
| salt | String | 塩分(g) |

実際のJSONオブジェクトを以下に示します．  
<details><summary>2018年9月13日の献立情報JSONオブジェクト</summary><div>

```json
{
	"code": 200,
	"date": "20180913",
	"breakfast": {
		"menu_list": [
			"ライス",
			"漬物",
			"パン・ジャム・マーガリン",
			"ウィンナー",
			"コーンスクランブル",
			"キャベツと油揚げの味噌汁"
		],
		"nutritive_list": {
			"calorie": "828",
			"carbohydrate": "110.8",
			"lipid": "14.2",
			"protein": "24.4",
			"salt": "2.9"
		}
	},
	"lunch": {
		"menu_list": [
			"塩らーめん",
			"揚げ餃子",
			"ライス",
			"牛乳"
		],
		"nutritive_list": {
			"calorie": "459",
			"carbohydrate": "196.7",
			"lipid": "16.2",
			"protein": "32.4",
			"salt": "6.6"
		}
	},
	"dinner": {
		"menu_list": [
			"ライス",
			"漬物",
			"油淋鶏",
			"ブロッコリーの辛子マヨ和え",
			"キャベツサラダ",
			"もやしと麩の味噌汁"
		],
		"nutritive_list": {
			"calorie": "794",
			"carbohydrate": "130.8",
			"lipid": "15.1",
			"protein": "28.6",
			"salt": "3.7"
		}
	}
}

```
</div></details>
