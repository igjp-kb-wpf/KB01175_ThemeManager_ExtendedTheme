# ThemeManager – 既存テーマの拡張、一部のコントロールのスタイルを変更/追加

ThemeManager で、既存の MetroDark テーマを元に、一部のコントロールのスタイルだけを変えた拡張テーマを作るサンプルです。
MetroDark テーマの WPF 標準コントロール用リソースをマージしたリソースファイルを用意し、Button と Border のスタイルを上書きします。
`MetroDarkTheme` を継承したテーマクラスで、標準コントロールのリソースの場所を、このリソースファイルに差し替えています。

詳しい解説は、KB 記事「[ThemeManager – 既存テーマの拡張、一部のコントロールのスタイルを変更/追加](https://kb.jp.infragistics.com/?p=1175)」を参照してください。

## ポイント

- [ExtendedMetroDark.MsCoreControls.xaml](Sample/Sample/Themes/ExtendedMetroDark.MsCoreControls.xaml): MetroDark のリソースをマージして、Button と Border の `Style` を上書きしています。
- [ExtendedMetroDarkTheme.cs](Sample/Sample/ExtendedMetroDarkTheme.cs): `MetroDarkTheme` を継承し、`ConfigureControlMappings` で `ControlMappingKeys.MsCoreControls` の場所を差し替えています。
- [MainWindow.xaml.cs](Sample/Sample/MainWindow.xaml.cs): `ThemeManager.ApplicationTheme` に、拡張テーマのインスタンスを設定しています。

## 実行方法

Visual Studio でソリューション `Sample.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.1 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.Themes.MetroDark.v19.1`, `InfragisticsWPF4.v19.1`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
