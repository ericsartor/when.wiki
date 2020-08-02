Behind the scenes, *When* uses the native `KeyboardEvent.which` property to keep track of key statuses.  The way you tell *When* which key you want to register is through a string name that is named for the primary character on each key.  You can address most of these by using either the literal character (with some exceptions), or using its name.

Cross browser inconsistencies are accounted for.

Currently, only the standard QWERTY layout is supported, though more are planned for the future.

The map of names can be found here:

| primary | secondary | word1 | word2 | note |
|--------|-------|-------|-----|----|
|||ctrl
|||alt
|||shift
|||left_meta|meta|most browsers treat left and right meta keys the same|
|||right_meta
|||escape
|||f1
|||f2
|||f3
|||f4
|||f5
|||f6
|||f7
|||f8
|||f9
|||f10
|||f11
|||f12
|||f13
|||f14
|||f15
|||f16
|||f17
|||f18
|||f19
|||scroll_lock
|||pause_break
|||context_menu
`|~|grave_accent|tilde
|||num1||the "1" character can't be used because the numpad "1" key also uses the same character
|||num2||the "2" character can't be used because the numpad "1" key also uses the same character
|||num3||the "3" character can't be used because the numpad "1" key also uses the same character
|||num4||the "4" character can't be used because the numpad "1" key also uses the same character
|||num5||the "5" character can't be used because the numpad "1" key also uses the same character
|||num6||the "6" character can't be used because the numpad "1" key also uses the same character
|||num7||the "7" character can't be used because the numpad "1" key also uses the same character
|||num8||the "8" character can't be used because the numpad "1" key also uses the same character
|||num9||the "9" character can't be used because the numpad "1" key also uses the same character
|||num0||the "0" character can't be used because the numpad "1" key also uses the same character
||_|hyphen|underscore|the "-" character can't be used because the "numpad_subtract" key also uses the same character
=||equals||the "+" character can't be used because the "numpad_add" key also uses the same character
|||backspace
|||tab
|||caps_lock
|||space
[|{|left_square_bracket|left_curly_bracket
]|}|right_square_bracket|right_curly_bracket
&#92;|\||backslash|pipe
;|:|semicolon|colon
'|"|apostrophe|quote
,|<|comma|less_than
||>|period|greater_than|the "." character can't be used because the numpad "decimal" key also uses the same character
||?|forward_slash|question_mark|the "/" character can't be used because the numpad "divide" key uses the same character
|||enter
|||insert
|||home
|||page_up
|||delete
|||end
|||page_down
|||arrow_up
|||arrow_right
|||arrow_down
|||arrow_left
|||num_lock
|||numpad_divide||the "/" character can't be used because the "forward_slash" key also uses the same character
|||numpad_multiply||the "*" character can't be used because the number row "8" key also uses the same character
|||numpad_subtract||the "-" character can't be used because the "hyphen" key also uses the same character
|||clear
|||numpad_add||the "+" character can't be used because the "equals" key also uses the same character
|||numpad_decimal||the "." character can't be used because the "period" key also uses the same character
|||numpad0||the "1" character can't be used because the number row "1" key also uses the same character
|||numpad1||the "2" character can't be used because the number row "1" key also uses the same character
|||numpad2||the "3" character can't be used because the number row "1" key also uses the same character
|||numpad3||the "4" character can't be used because the number row "1" key also uses the same character
|||numpad4||the "5" character can't be used because the number row "1" key also uses the same character
|||numpad5||the "6" character can't be used because the number row "1" key also uses the same character
|||numpad6||the "7" character can't be used because the number row "1" key also uses the same character
|||numpad7||the "8" character can't be used because the number row "1" key also uses the same character
|||numpad8||the "9" character can't be used because the number row "1" key also uses the same character
|||numpad9||the "0" character can't be used because the number row "1" key also uses the same character
a
b
c
d
e
f
g
h
i
j
k
l
m
n
o
p
q
r
s
t
u
v
w
x
y
z