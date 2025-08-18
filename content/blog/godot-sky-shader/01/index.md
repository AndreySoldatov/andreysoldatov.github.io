+++
title = "Godot sky shader Part 1 (Working title)"
date = 2025-08-17
description = "Longread about my journey of creating semi-realistic sky shader for Godot game engine"

[taxonomies] 
tags = ["godot", "shaders", "glsl", "ray marching", "gamedev"]

[extra]
katex = true
mermaid = true
toc = true
+++

TODO

|hello|world|again|
|----|----|----|
|hello|world|again|
|hello|world|again|
|hello|world|again|
|hello|world|again|

<p style="text-align:center;">Fig. 1) This table show no respect for anyone (and also this caption is a test of centered text)</p>


```rust
// Macro playground for syntax highlighting
#![allow(unused_macros)]
#![allow(unused_imports)]

use std::collections::HashMap;

// Declarative macros
macro_rules! map {
    ($( $key:expr => $val:expr ),* $(,)?) => {{
        let mut hm = HashMap::new();
        $( hm.insert($key, $val); )*
        hm
    }};
}

macro_rules! vec_of_strings {
    ($($x:expr),* $(,)?) => {
        vec![$($x.to_string()),*]
    };
}

// Macro that generates a function
macro_rules! make_adder {
    ($name:ident, $n:expr) => {
        fn $name(x: i32) -> i32 {
            x + $n
        }
    };
}

// Recursive macro
macro_rules! nested_print {
    () => {};
    ($head:expr $(, $tail:expr)*) => {
        println!("{}", $head);
        nested_print!($($tail),*);
    };
}

// Higher-order macro (macro that expands to another macro)
macro_rules! define_bool_ops {
    ($op_name:ident, $op:tt) => {
        macro_rules! $op_name {
            ($a:expr, $b:expr) => {
                $a $op $b
            };
        }
    };
}

define_bool_ops!(and_op, &&);
define_bool_ops!(or_op, ||);

// Macro-generated code in action
make_adder!(add_five, 5);

fn main() {
    let hm = map! {
        "one" => 1,
        "two" => 2,
        "three" => 3,
    };

    let greetings = vec_of_strings!["hello", "rust", "macros"];

    println!("HashMap: {:?}", hm);
    println!("Strings: {:?}", greetings);
    println!("5 + 5 = {}", add_five(5));

    nested_print!("a", "b", "c", 123);

    println!("true && false = {}", and_op!(true, false));
    println!("true || false = {}", or_op!(true, false));
}
```