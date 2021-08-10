:toc: macro
:toclevels: 5

= InputExc

toc::[]

[NOTE]
====
This document is a machine translation.
====

== About InputExc

InputExc is an application for sending keyboard information to any application using a Bluetooth-connected gamepad.

You can manipulate the application from the gamepad by assigning any keyboard shortcut to a button on the gamepad.


== 使い方

=== ゲームパッドを認識させる

InputExcを使うには、まずはじめにBluetooth接続のゲームパッドをMac側に認識させる必要があります。

Bluetooth接続の方法については以下のAppleサポートページを参考にしてみてください。

- https://support.apple.com/ja-jp/guide/mac-help/blth1004/mac[BluetoothデバイスをMacに接続する]
- https://support.apple.com/ja-jp/guide/mac-help/blth1008/mac[MacでBluetoothのオン/オフを切り替える]

=== InputExcを起動してアプリとゲームパッドを割り当てる

Bluetooth接続のゲームパッドをMac側に認識させることができたら、InputExcを起動します。 +
InputExcを起動しただけの状態では、以下の画面の様に何も選択されていない状態になっています。

image::https://github.com/MizunagiKB/InputExc/blob/master/doc/res/inputexc_launch.png[usage,width=240]

この画面では以下の二つの設定を行います。

* InputExcを使用したいアプリケーションの選択
* Bluetooth接続のゲームパッドを選択

==== InputExcを使用したいアプリケーションの選択

上段のリストから使用するアプリケーションを選択します。

例えば *ArtRage Vitae* をゲームパッドで制御したい場合は、一覧からArtRage Vitaeを選択します。

> この一覧は対象となるアプリケーションが起動していないと表示されません。 +
> もしアプリが起動しているのに一覧にない場合は、Reloadボタンを押してから再度確認してみてください。

==== Bluetooth接続のゲームパッドを選択

下段のリストから利用するゲームパッドを選択します。

選択が完了すると画面が切り替わります。

==== 対応しているゲームパッドについて

現在対応しているゲームパッドは以下のものとなります。

* TABMATE
* Joy-Con (L)
* Joy-Con (L)
* DUALSHOCK 4 Wireless Controller
* Xbox Wireless Controller

=== 基本画面の説明

ゲームパッドを選択すると以下の様な画面に切り替わります。

image::https://github.com/MizunagiKB/InputExc/blob/master/doc/res/inputexc_use.png[usage,width=240]

この画面は、状態確認と動作設定を兼ねた画面となっています。

ゲームパッドによっては複数のモードを切り替えられるものがあり、その場合はタブが複数表示されます。

例えば、TABMATEであればクリップボタンを押すことで、 Red, Blue, Red blink, Blue blinkという四種類のモードを切り替えることができる様になっており、それにあわせた設定を個別に割り当てることができます。

[cols="1,5"]
.ボタン設定
|=======
|名称
|ゲームパッドのボタン名称。

^|⇧
|shiftキーを押しながらの動作を指定する場合はチェックを有効にします。
^|⌃
|controlキーを押しながらの動作を指定する場合はチェックを有効にします。
^|⌥
|optionキーを押しながらの動作を指定する場合はチェックを有効にします。
^|⌘
|commandキーを押しながらの動作を指定する場合はチェックを有効にします。
^|post
|postToPidをpostとして送信する場合はチェックを有効にします。 +
一部のアプリではうまくボタンが認識されない場合があります。 +
その場合はチェックを有効にすると改善される場合があります。
^|入力内容
|ボタンを押した時のキーボード入力を文字を指定してください。 +
アルファベット小文字による指定をします。 +
EnterやEscといった文字以外のキーボード入力の場合は、特別に用意された文字を設定します。
|=======

==== 特殊な文字

* RETURN, TAB, SPACE, DELETE, ESCAPE, END
* F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12
* HELP, HOME, PGUP, PGDN
* LEFT, RIGHT, DOWN, UP

設定が完了したら、Device Openボタンを押すことで利用可能になり、Device Closeボタンを押すことで解除されます。

==== 保存方法と保存場所

設定が正しく動作しているのであれば、Saveボタンを押すことで次回起動時に現在の設定内容が復元されます。

設定内容は __~/.InputExc/configure.json__ に保存されます。
