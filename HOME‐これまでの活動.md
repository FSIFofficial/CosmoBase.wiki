
[/app/page.tsx](https://github.com/FSIFofficial/CosmoBase/blob/main/app/page.tsx#L18-L23)

18-23行目
```ruby:page.tsx
  const [stats, setStats] = useState<StatsData>({
    events: "0",        //開催イベント数
    participants: "24", //参加者数
    collaborations: "0",//コラボレーション実績
    media: "0",         //メディア掲載
  })
```
このコードの数字を変えることで反映される。
※2026年2月16日現在 表示用コードはコメントアウトしてあるため表示されてない。