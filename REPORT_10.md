# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724116
## URLとファイルの対応
Next.jsでは、URLとファイルの配置が対応している。app/page.tsx はトップページ、app/about/page.tsx はAboutページ、app/todos/page.tsx はTODOページに対応している。それぞれのURLにアクセスすることで、対応するページが表示されることを確認した。
## layoutとchildrenの役割
app/layout.tsx は複数のページで共通して使用するレイアウトを定義するファイルである。children は各ページの内容を受け取る役割を持ち、共通のヘッダーやナビゲーションの下に各ページの内容を表示する。
import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
      {children}
      </body>
   </html>
  );
}
## 3ページの動作確認
トップページ、Aboutページ、TODOページの3ページが正常に表示されることを確認した。また、ナビゲーションのリンクから各ページへ移動できることも確認した。
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Web Engineering TODO</h1>
      <p>Next.jsでTODOアプリを少しずつ作る。</p>
      <Link href="/todos">TODO</Link>
    </main>
  );
}
