Our goal is to recreate last semester's demo with the new compiler. This version will be written in NetIR

Functions used in the demo:

{- Display print for demo -}
foreign print_idle : PIRSTDLIBLOC.string -> unit := "pirc.display:Display.print_idle";
foreign print_waiting : PIRSTDLIBLOC.string -> unit := "pirc.display:Display.print_waiting";
foreign print_sending : PIRSTDLIBLOC.string -> unit := "pirc.display:Display.print_sending";
foreign print_done : PIRSTDLIBLOC.string -> unit := "pirc.display:Display.print_done";

{- Display clear for console -}
foreign clear_console : unit -> unit := "pirc.display:Display.clear_console";

{- Sleep -}
foreign sleep : PIRSTDLIBLOC.int -> unit := "Unix.sleep";

display.ml:

(* ANSI color codes *)

let gray = "\027[90m"

let yellow = "\027[33m"

let blue = "\027[96m"

let green = "\027[32m"

(* let orange = "\027[38;5;214m" *)

let reset = "\027[0m"

let print_idle msg = Printf.printf "%s%s%s\n%!" gray msg reset

let print_waiting msg = Printf.printf "%s%s%s\n%!" yellow msg reset

let print_sending msg = Printf.printf "%s%s%s\n%!" blue msg reset

(* let print_recieved msg = Printf.printf "%s%s%s\n%!" orange msg reset *)

let print_done msg = Printf.printf "%s%s%s\n%!" green msg reset

let clear_console () = Printf.printf "\027[2J\027[H%!"


