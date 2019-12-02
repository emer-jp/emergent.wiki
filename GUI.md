 このページは、エマージェントのシミュレーションで[GoGi](https://github.com/goki/gi)を使用するにあたってのその他のTipsを記載しています。

# ツールバーへのメニュー追加

ツールバーでのアクションが多すぎる場合には、”メニュー”の中にアクションをまとめるのが良いでしょう。以下がそのためのサンプルコードです。

```Go
	smen := gi.AddNewMenuButton(tbar, "step")
	smen.SetText("Step")

	smen.Menu.AddAction(gi.ActOpts{Label: "Step Trial", Icon: "step-fwd", Tooltip: "Advances one training trial at a time.", UpdateFunc: func(act *gi.Action) {
		act.SetActiveStateUpdt(!ss.IsRunning)
	}}, win.This(), func(recv, send ki.Ki, sig int64, data interface{}) {
		if !ss.IsRunning {
			ss.IsRunning = true
			ss.TrainTrial()
			ss.IsRunning = false
			vp.SetNeedsFullRender()
		}
	})
       ....
```

