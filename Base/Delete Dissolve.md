[[Tool]]
Dissolve: Растворить: Удалить элемент, заполнив его, не оставив дырки.
Vertices: 
         Face Split: Порезать образовавшийся фэйс во избежание N-gona.
         Tear Boundaries: Не знаю, как сформулировать, но вообщем это отрывалка получившегося НЕ n-gonа, но только если фэйс эджем касается воздуха. Словно бы границу оторвали.
	         
Edges:
      Dissolve Vertices: Бонус растворения вертексов.
      Face Split: Шинкануть фэйсы  к свободным вертексам.

Faces: Не работает с заlooped в самих себя фейсах: ![[Pasted image 20231120183245.png]] 
This can be accessed quickly using the F key
      Dissolve Vertices: Растворяет вертексы convex выделения: ![[Pasted image 20231120185504.png]]![[Pasted image 20231120185522.png]]
      