
        .data
banner:     .asciiz "\n MIPS CALCULATOR \n"
menu:       .ascii  "1) ADD\n2) SUBTRACT\n3) MULTIPLY\n"
            .asciiz "4) DIVIDE\n5) EXIT\nEnter your choice (1-5): "
promptA:    .asciiz "Enter first integer  (A): "
promptB:    .asciiz "Enter second integer (B): "
resultMsg:  .asciiz "Result = "
remMsg:     .asciiz "   Remainder = "
divZeroMsg: .asciiz "Error: division by zero is not allowed.\n"
invalidMsg: .asciiz "Error: invalid choice. Please enter a number from 1 to 5.\n"
byeMsg:     .asciiz "\nCalculator closed. Goodbye!\n"
newline:    .asciiz "\n"

        .text
        .globl main
main:


# 1) Display the menu and read the user's choice

menu_loop:
        li      $v0, 4              # syscall 4 = print string
        la      $a0, banner
        syscall

        li      $v0, 4              # print the menu
        la      $a0, menu
        syscall

        li      $v0, 5              # syscall 5 = read integer -> $v0
        syscall
        move    $s0, $v0            # $s0 = user's choice

# 2) Check the user's choice (EXIT first, then range 1 to 4)

        li      $t0, 5
        beq     $s0, $t0, exit_program      # if user choice = 5 , then exit program

        slti    $t1, $s0, 1                 # $t1 = 1 if choice < 1
        bne     $t1, $zero, invalid_choice

        li      $t0, 4
        slt     $t1, $t0, $s0               # $t1 = 1 if 4 < choice
        bne     $t1, $zero, invalid_choice


# 3) Read the two integer operands A and B

        li      $v0, 4
        la      $a0, promptA                #print the string "Enter the first integer " from above
        syscall
        li      $v0, 5                      # read A
        syscall
        move    $s1, $v0                    # $s1 = A

        li      $v0, 4
        la      $a0, promptB
        syscall
        li      $v0, 5                      # read B
        syscall
        move    $s2, $v0                    # $s2 = B


# 4) Select the operation (jump to the matching block)

        li      $t0, 1
        beq     $s0, $t0, do_add            # if user choice = 1 , then jump to do_add
        li      $t0, 2
        beq     $s0, $t0, do_sub            # else if user choice = 2 , jump to do_sub
        li      $t0, 3
        beq     $s0, $t0, do_mul
        j       do_div                      # jumps to division because there is no other choice left

# 5) Arithmetic blocks

do_add:
        add     $s3, $s1, $s2              
        j       print_result

do_sub:
        sub     $s3, $s1, $s2              
        j       print_result

do_mul:
        mul     $s3, $s1, $s2               
        j       print_result

do_div:
        beq     $s2, $zero, div_by_zero     # check B == 0 BEFORE dividing
        div     $s1, $s2                    # LO = A / B ,  HI = A % B
        mflo    $s3                         # quotient saved into LO
        mfhi    $s4                         # remainder saved into HI

        li      $v0, 4
        la      $a0, resultMsg
        syscall
        li      $v0, 1                      # syscall 1 = print integer
        move    $a0, $s3
        syscall

        li      $v0, 4
        la      $a0, remMsg
        syscall
        li      $v0, 1
        move    $a0, $s4
        syscall

        li      $v0, 4
        la      $a0, newline
        syscall
        j       menu_loop                   # back to the menu


# 6) Output and error handlers

print_result: 
        li      $v0, 4
        la      $a0, resultMsg
        syscall
        li      $v0, 1
        move    $a0, $s3
        syscall
        li      $v0, 4
        la      $a0, newline
        syscall
        j       menu_loop

div_by_zero: # Prints "Error: division by zero is not allowed.\n" in the data. part

        li      $v0, 4
        la      $a0, divZeroMsg
        syscall
        j       menu_loop

invalid_choice:
        li      $v0, 4
        la      $a0, invalidMsg
        syscall
        j       menu_loop


# 7) EXIT

exit_program:
        li      $v0, 4
        la      $a0, byeMsg
        syscall
        li      $v0, 10                     # syscall 10 = exit
        syscall
