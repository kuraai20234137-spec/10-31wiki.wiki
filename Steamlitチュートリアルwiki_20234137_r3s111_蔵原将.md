# 10-31wiki
Steamlitチュートリアル説明資料
1. テキスト表示コンポーネント
2. データ表示コンポーネント
3. 入力ウィジェット（インタラクティブコンポーネント）
4. レイアウトコンポーネント
5. ステータス表示コンポーネント

## 1. テキスト表示コンポーネント

説明: テキストやフォーマット済みの説明を表示するためのコンポーネント群。

代表的なウィジェット（3つ以上）:
st.title("サンプルアプリ — テキスト表示")
st.header("ヘッダー")
st.subheader("サブヘッダー")

## コード
Markdownの例です。
import streamlit as st

st.title("Streamlit チュートリアル")
st.header("1. テキスト表示コンポーネント")
st.subheader("タイトル・見出しの使い方を学ぼう")

[Streamlit](https://streamlit.io)

## 2. データ表示コンポーネント

説明: 表形式やJSON、チャートなどデータを見せるためのコンポーネント群。

代表的なウィジェット（3つ以上）:

st.dataframe()  動的な表表示
st.table()      静的なテーブル表示
st.json()       JSON の整形表示

## コード
st.dataframe()の例
import streamlit as st
import pandas as pd
import numpy as np

st.title("DataFrame 表示コンポーネント")

st.header(" Table（静的表）")
st.table(df)

st.header("JSON表示")

sample_json = {
    "社員": {
        "名前": "田中太郎",
        "部署": "営業部",
        "実績": {"1月": 300, "2月": 420, "3月": 390}
    }
}

st.json(sample_json)



df = pd.DataFrame({
    "月": ["1月", "2月", "3月", "4月", "5月"],
    "売上": [120, 150, 170, 160, 180],
    "利益率": [0.25, 0.28, 0.30, 0.27, 0.31]
})

st.dataframe(df, use_container_width=True)

## 3. 入力ウィジェット（インタラクティブコンポーネント）

説明: ユーザーからの操作や入力を受け取り、アプリの内容を動的に変化させるためのコンポーネント群。

代表的なウィジェット（3つ以上）:

st.text_input()　　　　文字入力
st.text_area()　　　　　長文入力
st.number_input()　　　数値入力
## コード
import streamlit as st

st.title("テキスト入力ウィジェット")

name = st.text_input("名前を入力してください")

st.write("入力結果")
st.write(f"名前：{name}")

## 4. レイアウトコンポーネント

説明: UI の見た目・配置を整えるためのコンポーネント群。

代表的なウィジェット（3つ以上）:

st.sidebar()　サイドバーにウィジェットを配置
st.columns()　カラム分割して横並び配置
st.container()コンテンツのまとまりを作る


## コード
import streamlit as st

st.title("サイドバーの利用例")

with st.sidebar:
    st.header("設定メニュー")
    name = st.text_input("名前を入力")
    theme = st.radio("テーマ選択", ["Light", "Dark"])
    st.caption("※サイドバー内にウィジェットをまとめることができます")

st.write(f"こんにちは、{name} さん！（テーマ: {theme}）")


## 5. ステータス表示コンポーネント

説明: 処理状況や通知、成功／失敗の表示など、状態をユーザーに伝えるコンポーネント群。

代表的なウィジェット（3つ以上）:

st.success()	成功時の通知	
st.warning()	注意・警告	
st.error()	 エラー通知
##　コード
import streamlit as st

st.title("メッセージ表示コンポーネント")

st.success("処理が正常に完了しました！")
st.warning("注意：入力内容を確認してください。")
st.error("エラー：ファイルが見つかりません。")
