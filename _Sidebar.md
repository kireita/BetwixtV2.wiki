# Betwixt

<details><summary><b>Ease Class</summary><blockquote>
<details><summary> Ease Fields</summary><blockquote>  

Back  
Bounce  
Circ  
Cubic  
Elastic  
Expo  
Quad  
Quart  
Quint  
Sine  
</blockquote></details>
<details><summary> Ease Methods </summary><blockquote>

Linear 
</blockquote></details>
</blockquote></details>
</blockquote></details>
</blockquote></details>

<details><summary><b>Ease.Generic Class </summary><blockquote>
<details><summary> Generic Methods</summary><blockquote>
Create  
CreateFromIn  
CreateFromOut  
InOut  
Reverse  
</blockquote></details>
</blockquote></details>
</blockquote></details>
</blockquote></details>

EaseFunc Delegate

<details><summary><b>IEase Interface </summary><blockquote>
<details><summary>IEase Methods </summary><blockquote>
  
In  
InOut  
Out
</blockquote></details>
</blockquote></details>
</blockquote></details>
</blockquote></details>

LerpFunc<_T_> Delegate

<details><summary><b>Tweener< T> Class</summary><blockquote>
<details><summary>Constructor </summary><blockquote>

(T, T, Double, EaseFunc, LerpFunc<_T_>)  
(T, T, Single, EaseFunc, LerpFunc<_T_>)  
(T, T, TimeSpan, EaseFunc, LerpFunc<_T_>)  
</blockquote></details>
<details><summary>Methods </summary><blockquote>
<details><summary>Reset</summary><blockquote>

Reset()  
Reset(T)  
</blockquote></details>

Reverse  
Start  
Stop  
ToString
<details><summary>Update </summary><blockquote>

Update(Double)  
Update(Single)  
</blockquote></details>
</blockquote></details>
<details><summary>Properties </summary><blockquote>

Running  
Value 
</blockquote></details>
<details><summary>Events </summary><blockquote>
OnEnd 
</blockquote></details>
</blockquote></details>
</blockquote></details>
</blockquote></details>

Tweener<T__>.OnEndHandler Delegate
