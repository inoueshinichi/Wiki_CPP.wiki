### 参考
+ 


### ポイント
+ スレッドベース(std::thread)からタスクベース(std::async)への移行を推奨.
+ 標準C++では, プラットフォーム固有のスレッド機能(pthread, windows thread)のような詳細なカスタムを用意していない.
+ std::threadは`native_thread_handle()`を用意している.
+ 詳細カスタム出ない限り, std::acyncを使うことを推奨.

### std::launch::asyncのフラグ
+ `std::launch::async` : 必ず非同期つまり, 別スレッド上で処理を行う
+ `std::launch::defered` : std::asyncが返したfutureに対して`get`or`wait`を呼び出したタイミングで実行. つまり，遅延型同期処理.
+ デフォルトフラグは, asyncとdeferedのor演算なので, 必ず別スレッドで動作させたい場合は, 必ず`std::launch::async`フラグに切り替えること.

### 注意点
+ デフォルトフラグのまま, スレッドローカル変数を使用すると問題が発生する.
+ タイムアウトを用いたwaitベースのループに影響する. 遅延タスクに対して, `wait_for`や`wait_util`を使用すると, std::asyncの戻り値は`std::future_status::defered`になる

```
auto fut = std::async(f);
if (fut.wait_for(os) == std::future_status::defered)
{
  // 遅延タスク
}
else
{
  // 並列タスク
  while (fut.wait_for(100ms) != std::future_status::ready);
}
```

### 完全並行タスク
```
template <typename F, typename... Args>
inline std::future<typename std::invoke_of<F(Args...)>::type>
reallyAsync(F&& f, Args&&... params)
{
  return std::async(std::launch::async, std::forward<F>(f), std::forward<Args>(params)...);
}
```