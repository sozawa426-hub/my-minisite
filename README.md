2. git log --oneline と git show で履歴を確認し、README.md に貼る
   
PS C:\Users\sozaw\OneDrive\ドキュメント\git_02> git log --oneline
>> git show
2d1f228 (HEAD -> main, origin/main) 今学んでいることを追加
db46047 趣味を修正
5f98870 自己紹介を追加
e0042a8 Add style.css
2a20168 Add index.html
commit 2d1f22816815cb6489ce115673c5f411aa47b1a4 (HEAD -> main, origin/main)
Author: Sozawa426-hub <s.ozawa426@gmail.com>
Date:   Thu Dec 10 10:11:35 2026 +0900

    今学んでいることを追加

diff --git a/index.html b/index.html
index ce19543..fbd14ee 100644
--- a/index.html
+++ b/index.html
@@ -4,6 +4,7 @@
   <meta charset="UTF-8">
:


7. 最後にコミットし、２.と同様の内容をREADME.mdに追記（区別がつくように）する。

PS C:\Users\sozaw\OneDrive\ドキュメント\git_02> git log --oneline
>> git show
aa45ce2 (HEAD -> main) スタイルを調整
2d1f228 今学んでいることを追加
db46047 趣味を修正
5f98870 自己紹介を追加
e0042a8 Add style.css
2a20168 Add index.html
commit aa45ce2c682ded5ac28ba4976f200c37eade6b11 (HEAD -> main)
Author: Sozawa426-hub <s.ozawa426@gmail.com>
Date:   Thu Dec 10 10:31:55 2026 +0900

    スタイルを調整

diff --git a/.gitignore b/.gitignore
new file mode 100644
index 0000000..c50c96e
--- /dev/null
+++ b/.gitignore
@@ -0,0 +1 @@
:
commit aa45ce2c682ded5ac28ba4976f200c37eade6b11 (HEAD -> main)
Author: Sozawa426-hub <s.ozawa426@gmail.com>
Date:   Thu Dec 10 10:31:55 2026 +0900

    スタイルを調整

diff --git a/.gitignore b/.gitignore
new file mode 100644
index 0000000..c50c96e
--- /dev/null
+++ b/.gitignore
@@ -0,0 +1 @@
+memo.txt
:
