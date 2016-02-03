# Квази-цитирование
Квази-цитирование дает возможность вместо AST писать обычный, всем понятный, код. Например вместо написания {cons, 1, {atom, 1, a}, {cons, 1, {atom, 1, b}, {nil, 1}}} можно написать ast("[a,b].", 1). Таким образом квази-цитирование позволяет работать с AST абстрагируясь от его синтаксиса:

`ast(String, Line) -> AST.`
* _String_ - string, цитата, представляющая из себя код выражения, списка выражений, функцию на языке erlang.
* _Line_ - integer, номер строки который вставится в результирующий AST.

С помощью данного механизма можно конструировать не только термы, но и шаблоны:

`ast_pattern(String, Line) -> ASTPattern ast_pattern(String) -> ASTPattern`
* _String_ - string, паттерн цитаты, представляющий из себя код выражения, списка выражений, функцию на языке erlang.
* _Line_ - integer | unbound_variable | \_, может быть unbound переменной, в этом случае в нее "сматчится" значение строки. "\_" - означает что строки будут проигнорированы.

Важно понимать, что ast и ast_pattern это не вызовы функций, их вычисление (замена вызова ast/2 на AST терм) происходит во время компиляций, а не в риалтайме. Поэтому в качестве первого параметра (цитаты) можно использовать только "статические" строки:

```erlang
ast("a.", 1). % правильно

Str = "a.",   % неправильно
ast(Str, 1).
```

## Синтаксис цитирования

Цитата представляет собой законченное erlang выражение, либо набор выражений, либо функцию. Например:

* "A." - цитата;
* "A" - ошибка, выражение должно заканчиваться точкой;
* "a()." - цитата;
* "A =" - ошибка, не выражение;
* "a() -> b." - цитата;
* "a() -> b. c() -> d." - ошибка, функций не может быть несколько;
* "a() -> b; a() -> d." - корректно, функция содержит несколько предложений(clause);

### Переменные окружения

Существует 4 способа использовать переменные окружения в цитатах:

* $-переменные подразумевают вставку "как есть", т.е. они должны содержать AST. Можно использовать как в обычных цитатах так и в паттернах. Формат: $ValidVarName;
* @-переменные содержат value, и преобразуются в AST при в вставке. В цитатах-паттернах нельзя использовать unbound @-переменные. Формат: @ValidVarName.
* Наборы - переменные представляющие собой набор выражений, параметров и пр. Формат: ...$Name... .
* Наборы предложений (clause) - переменные представляющие собой список clause. Формат: [...$Name...].

Например:
```erlang
 % В Expr1 AST кода Var1 = a
 A = a,
 Expr1 = ast("Var1 = @A.", 1),

 % тоже самое через $: переменная B уже содержит AST-представление
 % атома 'b' и поэтому не требует разыменовывания в цитате.
 B = ast("b.", 1),
 Expr2 = ast("Var2 = $B.", 1),

 % "матчим" в переменную VarName первый операнд оператора =
 ast_pattern("$VarName = $_") = Expr2, 

 % выведет {var, 1, 'Var2'}
 io:format("~p", [VarName]),

 % выведет Var1 = a
 io:format("~s", [pt_lib:ast2str(Expr1)]),

 % будет bad match
 ast_pattern("begin $Exprs end.") = ast("begin $Expr1, $Expr2 end.", 1),

 % ok
 ast_pattern("begin ...$Exprs... end.") = ast("begin $Expr1, $Expr2 end.", 1),

 % выведет "Var1 = a, Var2 = b"
 io:format("~s", [pt_lib:ast2str(Exprs)]),

 % Сформировали новый блок
 ast("begin Var3 = c, ...$Exprs..., Var4 = d end.", 1),
```

### Синтаксис предложений (clauses)

`( ...список параметров... ) when ...гварды... -> ...список выражений... .`

**Примечание:** в случае case список параметров состоит из одного элемента.

Например:

```erlang
 % такой clause можно использовать как в функции так и в кейсе
 Clause1 = ast("(A) when is_list(A) -> log:error("error here").", 1),

 % а такой только в функции или в фуне (в кейсе нельзя т.к. 2 параметра)
 Clause2 = ast("(A, B) when is_atom(A) -> log:error("error here").", 1),
 
 % матчинг:

 % bad match, т.к. в Clause1 2 параметра
 % ast_pattern("($Param1, $_) when ...$_... -> $_.") = Clause1
 
 % Сматчили в переменную Param1 первый параметр Clause2
 ast_pattern("($Param1, $_) when ...$_... -> $_.") = Clause2

 % Сматчили все параметры в Params
 ast_pattern("(...$Params...) when ...$_... -> $_.") = Clause2
 
 % аналогично с выражениями
 ast_pattern("(...$_...) -> ...$Exprs... .") = Clause2

 Clause3 = ast("(A, B, C) -> log:error("error here").", 1),

 % Первые елементы можно матчить в отдельные переменные
 ast_pattern("($A, ...$Tail...) -> ...$_...") = Clause3,


 % Конструирование и матчинг гвардов:

 Guards1 = ast("check1, check2.", 1),
 Guards2 = ast("check3, check4.", 1),
 SingleGuard = ast("check5.", 1),

 Clause4 = ast("() when ...$Guards1...; ...$Guards2..., $SingleGuard -> ok.", 1),

 % получили: () when check1, check2; check3, check4, check5 -> ok

 % сматчили все гварды в переменную AllGuards
 ast_pattern("() when ...$AllGuards... -> ok.") = Clause4,

 % в First только check1, в Tail [check2], в Other [check3, check4, check5]
 ast_pattern("() when $First, ...$Tail...; ...$Other... -> ok.") = Clause4.
```

### Синтаксис функций

Кроме стандартного синтаксиса, для конструирования и матчинга функций с неизвестным кол-вом clause, имен функций и их арности можно применять следующий синтаксис:
* `имя_функции [...список clause...].`
* `имя_функции/арность [...список clause...].`

Например:

```erlang
 Clause1 = ast("(a) -> b.", 1),
 Clause2 = ast("(b) -> c.", 1),
 Clauses = [Clause1, Clause2],

 % функция с 2мя clause
 Fun = ast("foo [...$Clauses...].", 1).

 % матчим

 ast_pattern("$Name/$Arity [...$Clauses2...]") = Fun.
```

### Синтаксис фанов (fun)

Кроме стандартного синтаксиса:

`fun [...список clause...] end.`

```erlang
 % имеем некоторый фан
 Fun = ast("fun (a) -> b; (b) -> c end.", 1),

 % матчим в A список clause из фана
 ast_pattern("fun [...$A...] end.") = F,

 % можно создать статическую функцию с такими же clauses
 FName = foo,
 Function = ast("foo [...$A...].",1),

 % определяем арити
 ast_pattern("foo/$Arity [...$_...]") = Function,

 % фун из функции, с использованием пеменных окружения
 NewFun = ast("fun $FName/$Arity", 1).
```

### Синтаксис receive after

Кроме стандартного варианта возможно применение:

`receive [...список clause...] after Число -> ...список выражений... end.`

**Примечание:** after часть не является clause.

### Синтаксис try catch

Кроме стандартного синтаксиса:

* `try ...список выражений... catch [...список clause...] end.`
* `try ...список выражений... of [...список clause...] catch [...список clause...] end.`
* `try ...список выражений... of [...список clause...] catch [...список clause...] after ...список выражений... end.`

**Примечание:** если необходимо сформировать clause в catch части отдельно от блока try catch но необходимо использовать след синтаксис:

`({класс, исключение, _}) -> список выражений`

Например:

```erlang
 % оборачивание clause в try catch

 ast_pattern("(...$Params...) -> ...$Exprs... .") = Clause,

 ast("
    (...$Params...) -> 
        try
            DoPreProcessing(),
            ...$Exprs...,
            DoPostProcessing()
        catch 
            E -> HandleError(E)
        end.", 1)
```

# Модуль pt_lib
Модуль pt_lib предназначен для модификации AST (Abstract Syntax Tree). Для использования библиотеки необходимо **обязательно** включить следующий .hrl файл и прописать зависимость от pt_lib:

## Типы данных
* **AST** - Erlang term, Abstract Syntax Tree;
* **ASTPattern** - Erlang шаблон дерева AST.

## Обработка ошибок
Все функции pt_lib в случае возникновения ошибки бросают исключения класса throw следующего формата:
* `{parse_error, {ASTLine, Module, ErrorDescriptor}}` - ошибка в обрабатываемом AST в строке ASTLine. ASTLine = integer(), номер строки в AST в которой ошибка; Module = atom(), имя модуля сгенерировавшего ошибку; ErrorDescriptor = term(), описание ошибки.
* `{error, {Module, {FileName, Line}, ErrorDescriptor, Callstack}}` - ошибка в коде который обрабатывает AST. Module = atom(), имя модуля сгенерировавшего ошибку; FileName = string(), имя файла в котором произошла ошибка; Line = integer(), номер строки в файле FileName в которой ошибка. ErrorDescriptor = term(), описание ошибки; Callstack = [{module, function}], колстек.
* `{internal_error, {Module, {FileName, Line}, ErrorDescriptor, Callstack}}` - внутренняя ошибка в pt_lib. Module = atom(), имя модуля сгенерировавшего ошибку; FileName = string(), имя файла в котором произошла ошибка; Line = integer(), номер строки в файле FileName в которой ошибка; ErrorDescriptor = term(), описание ошибки; Callstack = [{module, function}], колстек.

## Интерфейс
* `match(AST, ASTPattern) -> [AST]`

 Возвращает список поддеревьев AST удовлетворяющих шаблону ASTPattern. Например:
 ```erlang
% вернет список всех вызовов foo/1
pt_lib:match(AST, ast_pattern("foo($_).",_))
```
* `replace(AST, ASTPattern, Value) -> AST`

 Возвращает AST в котором все поддеревья удовлетворяющие шаблону ASTPattern заменены на Value.
* `replace(AST, ASTPattern, Guards, Value) -> AST`

 Возвращает AST в котором все поддеревья удовлетворяющие шаблону ASTPattern заменены на Value. Например:
 ```erlang
%% заменяет все вызовы foo/1 от атомов на goo/1
pt_lib:replace(AST,
    ast_pattern("foo($A).", Line), % Шаблон
    pt_lib:is_atom(A),             % Guard
    ast("goo($A).", Line)).        % На что заменяем
```
* `replace(AST, [Replace]) -> AST`
 `Replace = {ASTPattern, Guards, Value} | {ASTPattern, Value}`. Возвращает AST в котором все поддеревья удовлетворяющие шаблону ASTPattern заменены на Value. Например:
 ```erlang
%% заменяет все вызовы foo/1 от атомов на goo/1,
%% а вызовы от листов на doo/1
pt_lib:replace(AST,
    [{
        ast_pattern("foo($A).", Line),
        pt_lib:is_atom(A),
        ast("goo($A).", Line)},
    {
        ast_pattern("foo($A).", Line),
        pt_lib:is_list(A),
        ast("doo($A).", Line)
    }]).
```
* `replace_first(AST, ASTPattern, Value) -> AST`

 Аналогично replace но заменяется только первое поддерево удовлетворяющее шаблону ASTPattern.
* `replace(AST, Fun) -> AST`

 `Fun = fun(Elem) -> NewElem` Каждое поддерево SubTree в AST заменяет на Fun(SubTree) (аналог lists:map).
* `replace(AST, Fun) -> AST`

 `Fun = fun(Elem) -> NewElem` Каждое поддерево SubTree в AST заменяет на Fun(SubTree) (аналог lists:map).
* `replace_fold(AST, Fun, InitAcc) -> {AST, ResAcc}`

 `Fun = fun(Elem, AccIn) -> {NewElemen, AccOut}` Аналогично replace(AST, Fun) но позволяет передавать аккумулятор. (аналог lists:mapfoldl)
* `get_module_name(AST) -> Module`

 `Module = atom()` Вытаскивает имя модуля из AST модуля.
* `get_file_name(AST) -> Filename`

 `Filename = string()` Вытаскивает имя файла из AST.
* `get_attribute_value(Attribute, AST) -> [AttributeValue]`

 `AttributeValue = term()` Возвращает список атрибутов из AST. Например в исходном коде:
 ```erlang
-attr1(a).
-attr2(b).
-attr1([c,d]).
```
 тогда при модификации можно писать:
 ```erlang
A = pt_lib:get_attribute_value(attr1, AST), % [a,c,d]
B = pt_lib:get_attribute_value(attr2, AST),% [b]
```
* `ast2str(AST) -> ASTString`

 Преобразует AST в текстовое представление. Например:
 ```erlang
% выводит "A = 1"
io:format("~s", [pt_lib:ast2str(ast("A = 1.", 1))]).
```
* `str2ast(Str, Line) ->`

 Строит AST на основе текстового представления программы. Примечание: главное отличие вызова str2ast от использования цитирования ast(Str, Line), в том что в первом случае это обычный вызов функции и соответственно параметр Str можно конструировать на лету, но в нем нельзя использовать синтаксис цитирования. Например:
 ```erlang
pt_lib:str2ast("a.", 1) =:= {atom, 0, a}
```
* `add_function(AST, FunAST) -> AST`

 Добавляет функцию описанную FunAST в дерево AST (и экспортирует ее). Например:
 ```erlang
pt_lib:add_function(AST, ast("double(X) -> 2 * X.", 0))
```
* `add_local_function(AST, FunAST) ->`
 
 Аналогично add_function только добавляет локальную функцию.
* `remove_function(AST, FunAST) -> AST`

 Удаляет функцию FunAST из AST. Например:
 ```erlang
[F] = pt_lib:match(ast_pattern("double/2 [...$_...].")),
pt_lib:remove_function(AST, F).
```
* `is_string(AST) -> true | false`

 Возвращает true если AST представляет собой переменную, т.е. является термом вида {string, _, _}. Может использоваться в гвардах.
* `is_atom(_Variable) -> true | false`

 Возвращает true если AST представляет собой атом, т.е. является термом вида {atom, _, _}. Может использоваться в гвардах.
* `is_list(_Variable) -> true | false`

 Возвращает true если AST представляет собой список, т.е. является термом вида {cons, _, _, _}, либо {nil, _}. Может использоваться в гвардах.
* `is_function(_Variable) -> true | false`

 Возвращает true если AST представляет собой функцию, т.е. является термом вида {function, _, _, _, _}. Может использоваться в гвардах.
* `is_fun(_Variable) -> true | false`

 Возвращает true если AST представляет собой fun, т.е. является термом вида {'fun', _, _, _}. Может использоваться в гвардах.
* `is_variable(_Variable) -> true | false`

 Возвращает true если AST представляет собой переменную, т.е. является термом вида {var, _, _}. Может использоваться в гвардах.
* `is_tuple(_Variable) -> true | false`

 Возвращает true если AST представляет собой кортеж, т.е. является термом вида {tuple, _, _}. Может использоваться в гвардах.
* `is_term(AST) -> true | false`

 Возвращает true если AST представляет собой erlang term. !Нельзя использовать в гвардах.
* `is_term_or_var(AST) -> true | false`

 Возвращает true если AST представляет собой erlang term либо переменную. **Нельзя использовать в гвардах.** Например: 
 ```erlang
pt_lib:is_term_or_var(ast("{a, b, c, D}", 0)) =:= true
pt_lib:is_term_or_var(ast("{a, b, c, f(D)}", 0)) =:= false
```
* `list_map(Fun, ListAST) -> ListAST`

 Fun = fun (Element) -> NewElement Аналог lists:map для cписков в форме AST.
* `list_map_fold(Fun, InitAcc, ListAST) -> {ListAST, ResAcc}`

 Fun = fun (Element, Acc) -> {NewElement, Acc} Аналог lists:mapfoldl для списков в форме AST.
* `list_fold(Fun, InitAcc, ListAST) -> ResAcc`

 Fun = fun (Element, Line, Acc) -> Acc Аналог lists:foldl для списков в форме AST.
* `list_foldr(Fun, InitAcc, ListAST) -> ResAcc`

 Fun = fun (Element, Line, Acc) -> Acc Аналог lists:foldr для списков в форме AST.
* `list_reverse(ListAST) -> ListAST`

 Аналог lists:reverse для списков в форме AST.
* `list_concat(ListAST1, ListAST2) -> ListAST`

 Конкатенация двух списков.
* `create_new_ast(ModuleName) -> AST`

 Создает чистый AST для модуля с именем ModuleName.
* `compile_to_beam(AST, BeamDir) -> ok.`

 Компилирует заданный AST и в случае успеха сохраняет соответсвующий .beam
файл в директории BeamDir.
* `compile_and_load(AST) -> ok`

 Компилирует заданный AST и в случает успеха загружает полученный код.
* `compile(AST) -> {Module, Binary}.`

 Компилирует заданный AST и возвращает полученный binary() и имя модуля.
* `abstract(Term, Line) -> AST` 

 Преобразует терм в AST с заданной строкой. Например:
 ```erlang
pt_lib:abstract(a, 1) =:= {atom, 1, a}
```
* `format_error(ErrorDescription) -> String`
Возвращает текстовое представление ошибки.

## Пример
Пример использования pt_lib и квази-цитирования:
```erlang
%% склеивание атомов: a++b -> ab

parse_transform(AST, _) ->
    pt_lib:replace(AST,
            ast_pattern("$A_ast ++ $B_ast.", Line), % Pattern
            pt_lib:is_atom(A_ast) and pt_lib:is_atom(B_ast), % Guards
            begin
                A = erl_parse:normalize(A_ast),
                B = erl_parse:normalize(B_ast),
                AB = list_to_atom(atom_to_list(A) ++ atom_to_list(B)),
                pt_lib:abstract(AB, Line) % Result
            end).
```

# Модуль pt_recompilable
Позволяет модифицировать и пересобирать модуль во время работы. Необходимо включить заголовочный файл и прописать зависимость от pt_scripts:
```erlang
-include("parse_transform/include/pt_recompilable.hrl").
```
**Примечание:** этот инклюд должен быть последним в списке parse_transform инклюдов.

## Интерфейс
* `recompile_orig_module(ModuleName, PT_Fun, Options) -> ok | {error, Reason}`
ModuleName - atom, имя модуля для перекомпиляции.
* `PT_fun - fun(AST, Options) -> AST`
PT_fun - функция которая вызовется для модификации кода.
Options - [Option]
Перекомпилирует и загружает исходную (полученную при сборке проекта) версию кода модуля ModuleName, пропуская его через парсер PT_fun. При загрузке кода делается сначала soft_purge, затем load_binary.
* `recompile_orig_module(ModuleName, PT_Fun) -> ok | {error, Reason}`
recompile_cur_module(ModuleName, PT_Fun, []).
* `recompile_cur_module(ModuleName, PT_Fun, Options) -> ok | {error, Reason}`
ModuleName - atom, имя модуля для перекомпиляции.
PT_fun - fun(AST, Options) -> AST - функция которая вызовется для модификации кода.
Options - [Option]
Перекомпилирует и загружает последнюю загруженную c помощью pt_recompilable версию кода модуля ModuleName, пропуская его через парсер PT_fun. При загрузке кода делается сначала soft_purge, затем load_binary.
* `recompile_cur_module(ModuleName, PT_Fun) -> ok | {error, Reason}`
recompile_cur_module(ModuleName, PT_Fun, []).

## Пример самомодифицируемого модуля
```erlang
-module(test).

-include("parse_transform/include/pt_lib.hrl").
-include("parse_transform/include/pt_recompilable.hrl").

foo() -> 
   a.

change_foo(A) ->
   pt_recompilable:recompile_cur_module(
           ?MODULE, 
           fun ?MODULE:self_transformation/2, 
           [A]).

self_transformation(AST, [A]) ->
   pt_lib:replace(AST, 
           ast_pattern("foo/0 [...$_...].", Line), 
           ast("foo() -> @A.", Line)).
```
# Модуль pt_patrol
Patrol(PArse TRansfOrm Logger) используется в parse_transform скриптах для вывода отладочной информации и информации об ошибках. Необходимо включить заголовочный файл и прописать зависимость от pt_lib:
```erlang
-include("parse_transform/include/pt_patrol.hrl").
```
## Конфигурирование

Настройка (в скрипте parse_transform):
```erlang
-patrol([Opt]).

Opt = FileOpt | TTYOpt | SourceOpt
```
FileOpt = {file, Filename, Filter}, запись логов в файл Filename

TTYOpt = {tty, Filter}, запись логов на консоль

SourceOpt = {source, Filename}, сбрасывание модификаций) исходника в файл Filename итогового(после всех модификаций) исходника в файл Filename

Filename = string()

Filter = nothing, error, info, debug

В именах файла разрешены следующие макросы:
* **%ROOT** - путь к корню проекта
* **%MODULE** - модифицируемый модуль

## Интерфейс

* `debug(String) -> ok.`
Положить сообщение в лог с приоритетом debug.
* `debug(Format, Args) -> ok.`
Положить сообщение в лог с приоритетом debug.
* `info(String) -> ok.`
Положить сообщение в лог с приоритетом info.
* `info(Format, Args) -> ok.`
Положить сообщение в лог с приоритетом info.
* `error(String) -> ok.`
Положить сообщение в лог с приоритетом error.
* `error(Format, Args) -> ok.`
Положить сообщение в лог с приоритетом error.
* `exception(F) -> ok.`
То же самое что и error но присоединяет stacktrace, (имеет смысл использовать только в секции catch).
* `exception(F, A) -> ok.`
То же самое что и error но присоединяет stacktrace, (имеет смысл использовать только в секции catch).

## Пример
```erlang
-include("parse_transform/include/pt_lib.hrl").
-include("parse_transform/include/pt_patrol.hrl").

-patrol([
         {file, "%ROOT/log/%MODULE_transformation.log", info},
         {tty, info},
         {source, "%ROOT/log/sources/%MODULE.erl"}
        ]).

parse_transform(AST, _) ->
    % some modifications
    pt_patrol:error("Some error report ~p", [param]),
    AST.
```

# Макросы pt_macro
Для использования дополнительных "predefined" макросов необходимо включить  заголовочный файл и прописать зависимость от pt_scripts:
```erlang
-include("parse_transform/include/pt_macro.hrl").
```

## Макросы 
* `?FUNC` - atom, имя текущей функции в виде атома, включая арность.
* `?FUNC_STRING` - atom, имя текущей функции в виде строки, включая арность.
* `?REGEXP(RegExp)` - компиляция регулярного выражения на этапе компиляции проекта.
* `?REGEXP_OPT(RegExp, Options)` - компиляция регулярного выражения на этапе компиляции проекта. Синтаксис RegExp и Options можно посмотреть в man re.

## Пример

```erlang
-include("parse_transform/include/pt_macro.hrl").

foo() ->
   io:format("~p~n", [?FUNC]),
   io:format("~s~n", [?FUNC_STRING]),

   re:run("some str", ?REGEXP("s.*")),

   ok.

% Выведет:
% foo/0
% foo/0
```