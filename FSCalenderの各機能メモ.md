# はじめに
FSCalenderのドキュメントがわかりにくいから一個一個確認するために書く。
基本的にUIViewのClassをFSCalenderにした時に出てくる機能一覧のことを書きたいと思う。


### First Weekday
カレンダーの一番左の曜日を変更することができる。
数値はいくらでも大きく設定できるが、１日が第２週目の月曜日以降になることはない。

### Header Height
Viewの上に表示されているカレンダーの年月の幅を決められる。
iPhone8では150くらいがちょうど良さそう。

### Weekend Height
Viewの上に表示されているカレンダーの曜日の幅を決められる。

### Allows Selection
カレンダーの数字を選択する機能。
On、Offのどちらかを選択できる。

### Allows Multiple Selection
Allows Selectionを複数選択できるようになったやつ。
On、Offのどちらかを選択できる。

### Adjust Boun...
ようわからん。

### Paging Enabled
カレンダーが縦に長いか、横に長いか。
On、Offのどちらかを選択できる。

### Scroll Enabled
横や縦のカレンダーをスクロールするかしないか。
On、Offのどちらかを選択できる。

### Row Height
Paging EnabledをOffにした時、縦のカレンダーになる。
そのカレンダーの各週の幅を決められる。

### Title Text Size
各日の数字のフォントサイズを変更できる。
デフォルトはおそらく１３。

### Subtitle Text Size
数字変えたけどよくわからんかった。
Subtitleってなんや。

### Weekday Text Size
曜日の文字のフォントサイズを変更できる。
デフォルトはおそらく１４。

### Header Title Text Size
年月の文字のフォントサイズを変更できる。
デフォルトはおそらく１６.５。

### Event Default Color
ようわからん。
多分その日の円の色が変わると予想してたけど違った。

### Event Selection Color
ようわからん。
多分日にちを選んだ時の円の色が変わると予想してたけど違った。

### Weekday Text Color
曜日の文字のフォントカラーを変更できる。

### Header Text Color
年月の文字のフォントカラーを変更できる。

### Header Date Format
年月の表記のフォーマットを変更できる。
デフォルトでは、「MMMM yyyy」である。
書式については、[ここ](https://capibara1969.com/2153/)を参照するといい。

### Header Minimum Dissolved Aplha
年月の文字の透明度を変更できる。
数値の範囲は”０〜１”で、デフォルトは０.１。

### Title Default Color
その月の日にちの文字の色を変更できる。

### Title Selection Color
選択した日にちの文字の色を変更できる。

### Title Today Color
その日にちの文字の色を変更できる。

### Title Placeholder Color
前後の月の日にちの文字の色を変更できる。

### Title Weekend Color
土日の日にちの文字の色を変更できる。

### SubTitle Default Color
### SubTitle Selection Color
### SubTitle Today Color
### SubTitle Placeholder Color
### SubTitle Weekend Color
この５つ、SubTitleが何者かわからんからわからん

### Selection Color
選択した日にちの円の色が変更できる。

### Today Color
その日の円の色が変更できる。

### Today Selection Color
わからん

### Border Default Color
各日にちの円の縁の色が変更できる。

### Border Selection Color
選択した日にちの円の縁の色が変更できる。

### Border Radius
各日にちの円の形を変更できる。
数値の範囲は０〜１で、デフォルトは１。

### Use Very Short Weekday Symbols
曜日がそれぞれ頭文字のみを表示するか、最初の３文字を表示するかを設定できる。

### Fake Subtitles
わかr((

### Fake Event Dots
わk((

### Faked Selected Day
Storyboard上の選択された日にちが変わる。