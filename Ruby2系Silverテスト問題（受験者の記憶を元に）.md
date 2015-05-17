
```
 p 5 * " bar "
=> 
```

```
arr = ["ab/n","CD/n","e"]
p arr.grep(/\A[a-z]/)
=>
```

```
p "1,2,3,1,2,3,1,2,3".delete(2)
=>
```
```
p [0,1,2,3,4,5,6].detect { | x | x >3 }
=>
```
```
puts "0123456789".delete("0-26-8")
=>
```
```
t = Time.mktime(1998,9,20)
p t.________("%Y/%m/%d)
=>1998/9/20
```
```
x = true
x or y = true
p y
=>
```
```
ary1 = ["Ruby","Java","Python","PHP"]
ary2 = ["Java","Python"]
ary1 _____ ary2 = ["Ruby","Python"]
```

```
[0,1,4,9].______{ | x , y | p [ x , y ] }
=>
```
```
ローカル変数の名前として正しいもの(２つ)
1.27ad
2.offset
3.R
4._kaa
22:13 
```
```
Ruby rubyにマッチするもの。(２つ)
/\A [Rr] [u] [b] [y]\z/
/\ARuby|ruby\z/
/\A [Rr] u b y\z/ 
/\AR|ruby\z/
```


```
x = 012
p x
```
```
[ "Ruby" , nil , 5 , "" ].compact
=>
```
```
str = "ab!cde!fgh!ijk!"
p str.index( " ! " ,3 )
=>
```


```
a = 1..10
a = a.◯◯→どのメソッドが入るか
=>[1,2,3,4,5,6,7,8,9,10]
```
```
b = [0,1,2,3,4,5,6,7,8,9,10]
p b.delete_if{|x|x % 2 == 0} #何が返るか
```
```
class Object
	def method1
		"hello,world!" 
	end
end
p 1984.method1  =>　#何が返るか
```
```
a = {1 :x}  #何が返るか
```
```
hash1 = {:fruit => "apple", :drink => "coffee", :food => "orange"}
hash2 = {:fruit => "banana", :drink => "water", :food => "humberger"}
p hash1.merge(hash2) #キーが同じ場合何が返るか
```

```
Fileクラスで引数としてファイル名だけ与えると何モードで開くか？
```
```
a = [1,2,3,4,5,6]
p a.sort{|a,b|-a <=> -b} #=>降順にするには４択のうちどれか。的な問題
```
```
数字のみでマッチするのはどれか
/\A[0-9]*\Z/ 
/\A[0-9][0-9]*\Z/ 
/\A[0-9]/ 
/\A[0-9]+.\Z/
```

```
h1 = { "x" => 100 , "y" => 200 , "z" => 300 }
h2 = { "v" => 500 , "w" => 600 , "x" => 700 }
h1.update(h2)
p h1
=>
```
```
この中でHashメソッドではないもの
1.each_pair
2.each
3.each_index
4.each_key
5.each_value
```
```
dt = "%d.%02d.%02d" ______ dt
1.<<
2./
3.%
4.*
```

```
h = 100
case h
when 150 < h
puts "high"
when 100 < h
puts "even"
else "low"
end
=>
```

```
t850 = -4.0
x = t850 <= -6.0 ? 'snow' : 'rain'
puts x
=>
```

```
Dirクラスでないもの2つ
1.Dir.rmdir
2.Dirbasename
3.Dir.pwd
4.Dir.extname
5.Dir.getwd
```