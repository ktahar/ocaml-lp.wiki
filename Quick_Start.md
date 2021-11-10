# Quick Start

Using ocaml-lp, you can build the model of Linear Programming (LP) and more generally, Mixed Integer Programming (MIP) in OCaml.

## Install

The recommended method to install ocaml-lp is using [OPAM](https://opam.ocaml.org/).

```bash
# optional but recommended to pin dev-repo as it's on quite early stage of development
opam pin lp --dev-repo
opam pin lp-glpk --dev-repo
opam pin lp-gurobi --dev-repo # if you have an access to Gurobi
opam install lp lp-glpk # lp-gurobi
```

We need a LP solver to solve the problem.
The ocaml-lp provides interfaces to [GLPK](https://www.gnu.org/software/glpk/) or [Gurobi](https://www.gurobi.com/).
We can also use other solvers by writing out the model in `*.lp` file
and then let the solver to load the file.

In this document we will use GLPK, which will be installed on `opam install lp-glpk`.

## Modeling

Below is a minimum example to define, write out and solve LP model.

```ocaml
let x = Lp.var "x"
let y = Lp.var "y"

let problem =
  let open Lp in
  let obj = maximize (x ++ y) in
  let c0 = x ++ (c 1.2 *~ y) <~ c 5.0 in
  let c1 = (c 2.0 *~ x) ++ y <~ c 1.2 in
  make obj [c0; c1]

let write () = Lp.write "my_problem.lp" problem

let solve () =
  (* For Gurobi, use Lp_gurobi instead *)
  match Lp_glpk.solve problem with
  | Ok (obj, xs) ->
      Printf.printf "Objective: %.2f\n" obj ;
      Printf.printf "x: %.2f y: %.2f\n"
        (Lp.PMap.find x xs) (Lp.PMap.find y xs)
  | Error msg ->
      print_endline msg

let () =
  if Lp.validate problem then (write () ; solve ())
  else print_endline "Oops, my problem is broken."
```

## Build / Run 

Single command like below may suffice to build our program (assuming file name `main.ml`).

```bash
ocamlfind ocamlopt -package lp,lp-glpk -linkpkg -o main main.ml
```

By executing `./main`, model file `my_problem.lp` will be generated
and the optimal solution will be printed out.

### Gurobi

You can use another interface to Gurobi if you have an access.
For that, you have to specify linker flag for Gurobi C library,
by appending `-cclib -lgurobiXY`, where XY is Gurobi version (e.g. 91).

Full Makefile or dune file will be something like below.

```make
SOURCE := main.ml
OUTPUT := main
FLAGS := -package lp,lp-gurobi -linkpkg -cclib -lgurobiXY

.PHONY: clean

$(OUTPUT): $(SOURCE)
    ocamlfind ocamlopt $(FLAGS) -o $(OUTPUT) $(SOURCE)

clean: 
    $(RM) *.o *.cmi *.cmo *.cmx $(OUTPUT)
```

```dune
(executable
 (name main)
 (libraries lp lp-gurobi)
 (flags :standard -cclib -lgurobiXY)
)
```