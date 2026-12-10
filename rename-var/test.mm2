; === 1. Basic shared variables ===
(RENAME-COMMON t1 (Inheritance $a $b) (Inheritance $b $c))
(RENAME-COMMON t2 (Inheritance $a $b) (Likes $a $b))
(RENAME-COMMON t3 (Rel $a $b $c) (Rel $a $b $c))
(RENAME-COMMON t4 (Inheritance $a $b) (Likes $c $d))

; === 2. Duplicate occurrences of common variables ===
(RENAME-COMMON t5 (Inheritance $a $b) (Same $a $a))
(RENAME-COMMON t6 (Pair $a $b) (Cross $b $a $b $a $b))
(RENAME-COMMON t7 (Rel $a $b) (Top $a (Sub $a $b) $b))

; === 3. Nested expressions & empty shapes ===
(RENAME-COMMON t8 (Inheritance $a (Inheritance $b $c)) (Foo (Bar $b) (Baz (Qux $a) $d)))
(RENAME-COMMON t9 (A $a $b) (((B $a) $b) $c))
(RENAME-COMMON t10 ((($a))) ((($a))))
(RENAME-COMMON t11 ($a) ($a))
(RENAME-COMMON t12 (Inheritance $a $b) (Foo () (() ()) $b))
(RENAME-COMMON t13 () (Inheritance $a $b))
(RENAME-COMMON t14 (Inheritance $a $b) ())
(RENAME-COMMON t15 () ())

; === 4. Pre-indexed (var N) inputs with gaps ===
(RENAME-COMMON t16 (Inheritance (var 0) (var 5)) (Likes (var 5) (var 3)))
(RENAME-COMMON t17 (A (var 0) (var 3) (var 4)) (B (var 3) (var 4) (var 2)))
(RENAME-COMMON t18 (A (var 0) (var 2)) (B (var 4) (var 7)))
(RENAME-COMMON t19 (A (var 2) (var 9)) (B (var 9) (C (var 9) (var 1))))
