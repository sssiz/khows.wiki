### `CapsLock`키 대신 `Ctrl`키 사용하기

Ubuntu 14.04에서 기본으로 사용하는 XKB는 **ctrl:nocaps** 옵션을 지원한다.

`/etc/default/keyboard` 파일에서 지정할 수 있다.

```
XKBOPTIONS="ctrl:nocaps"
```

ref.
- persistent xkb settings
  http://ubuntuforums.org/showthread.php?t=2010897
- How to permanently switch Caps Lock and Esc
  http://askubuntu.com/questions/363346/how-to-permanently-switch-caps-lock-and-esc
- MovingTheCtrlKey - EmacsWiki
  http://www.emacswiki.org/emacs/MovingTheCtrlKey


### 한영키 사용하기

...

ref.
- Ubuntu XKB를 이용한 keyboard map 확장
  http://zapary.blogspot.kr/2014/08/ubuntu-xkb-keyboard-map.html
- Ubuntu 14.04 ibus 한영키 설정과 이슈
  http://zapary.blogspot.kr/2014/08/ubuntu-1404-Hangul-key.html