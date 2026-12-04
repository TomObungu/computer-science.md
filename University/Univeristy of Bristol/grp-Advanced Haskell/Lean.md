Consider a statement of trying to show an invalid statement:
$$
\begin{gather*}
\forall n,m \in \mathbb{N}. \exists k \in \mathbb{N} \frac{n}{m} = 2k+1 \\
\text{Consider some $n$ and $m$.} \\
\text{Let $k=\dots$. } \\ 
\text{We will now prove that $\frac{n}{m}=2k+1$. }
\end{gather*}
$$
This is general proof structure. We will firstly bind two statements, $\lambda n:\mathbb{N}$, $\lambda m.\mathbb{N}$. We the provide a $k$ and a proof $(\dots,P)$. It's a function, then a pair but the types are richer than the statement. 

Consider a proof to prove the associativity of natural numbers written in lean:

```Lean
theorem my_zero_add (n : Nat) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ n ih => rw [← Nat.add_assoc, ih]

theorem my_succ_add (m n : Nat) : (m + 1) + n = (m + n) + 1 := by
  induction n with
  | zero => rfl
  | succ n ih => rw [← Nat.add_assoc, ih, ← Nat.add_assoc]

theorem my_add_comm (m n : Nat) : m + n = n + m := by
  induction n with
  | zero => rw [Nat.add_zero, my_zero_add]
  | succ n ih => rw [← Nat.add_assoc, ih, my_succ_add]
```

```Haskell
data n = 0 | 5 n

add 0 m = m
add (5n) m = 5(add n m)
```

```Haskell
data [a] = [] | a : [a]
```

https://compcert.org/
https://agda.readthedocs.io/en/latest/getting-started/what-is-agda.html?googsrc=ai-uk