Welcome to the Extended-pgTap wiki!

pgTap described [here](https://testanything.org)

Mocking, faking and making your test independent
================================================

Examples of implementing mocking and faking functionality can be found [`on GitHub`](https://github.com/v-maliutin/pgtap/tree/examples_forking_and_mocking/examples).

Faking
------

Let's say we have a main table and a subordinate table.

    CREATE TABLE parent(
        some_id int primary key
    );

    CREATE TABLE child(
        parent_id int,
        some_data numeric,
        CONSTRAINT child_fk FOREIGN KEY(parent_id) REFERENCES parent(some_id)
    );

    --Your function simply sums up the values of the some_data column, filtering them by the master_id field.

    SELECT SUM(some_data) as sm FROM child WHERE parent_id = $1;

The main point here is that the parent table is intended exclusively for user input,
and you cannot make any assumptions about the values stored in the some_id field.
Consequently, you will not be able to insert any data into the child table until
the corresponding data exists in the parent table.

What you can do is drop the foreign key constraint, insert some data into the child table only,
and perform any necessary checks.

Please, do not worry that you've lost the relationship between tables and thus compromised relational integrity.
It's always well known which data are invalid for your system. Simply don't insert them. That's it.

### `fake_table()` ###

    PERFORM fake_table( :_table_ident, :_make_table_empty, :_leave_primary_key, :_drop_not_null, :_drop_collation, :_drop_partitions );
    PERFORM fake_table( :_table_ident, :_make_table_empty, :_leave_primary_key, :_drop_not_null, :_drop_collation );
    PERFORM fake_table( :_table_ident, :_make_table_empty, :_leave_primary_key, :_drop_not_null );
    PERFORM fake_table( :_table_ident, :_make_table_empty, :_leave_primary_key );
    PERFORM fake_table( :_table_ident, :_make_table_empty );
    PERFORM fake_table( :_table_ident );

**Parameters**

`:_table_ident`
: Text array of tables to be faked in the format 'my_schema.my_table'. Required.

`:_make_table_empty`
: Boolean. If TRUE the desired tables will be truncated. Optional. FALSE by default.

`:_leave_primary_key`
: Boolean. TRUE if you want primary key stay as is. Optional. FALSE by default.

`:_drop_not_null`
: Boolean. TRUE if you want not null constraints stay as is. Optional. FALSE by default.

`:_drop_collation`
: Boolean. Not yet implemented. Optional. FALSE by default.

`:_drop_partitions`
: Boolean. If TRUE any declarative partition of a table will be dropped. Works starting with PostgreSQL version 10.
Optional. FALSE by default.

Sometimes a table contains a lot of junk data, especially in a development environment.
However, to ensure that your test runs on completely valid data, you clear the table before testing,
insert valid data, and then run the check. This is why the _make_table_empty parameter is useful.
If you follow the steps outlined above, you can be assured that your test does not rely on
junk data and can be reproduced at any time. Example.

    perform fake_table(
        _table_ident => '{pgconf.account, pgconf.analytic, pgconf.osv, pgconf.transactions}'::text[],
        _make_table_empty => true,
		_leave_primary_key => false,
        _drop_not_null => false,
        _drop_collation => false
    );

 One note. The parameters `_leave_primary_key` and `_drop_not_null` are currently contradictory.
 If you'd like to keep a primary key while making all columns nullable
 `(_leave_primary_key => true, _drop_not_null => true)`, you'll receive a runtime error.
 This depends on whether the table truly has a primary key. I'm addressing this issue, but meanwhile,
 the solution is to set `_leave_primary_key => false`, `_drop_not_null => true`, and then immediately
 following the execution of 'fake_table', simply execute a command to create your primary key,
 e.g., alter table my_table add constraint...

 In general, it's important to remember that there's no way to create a primary key consisting
 of nullable columns. Furthermore, when creating a primary key across multiple columns,
 PostgreSQL automatically enforces a NOT NULL constraint on each one.

Mocking
-------

Imagine a situation where you have one function that is called by another function.
The first function (the inner one) has complex logic and depends on multiple tables.
The second function (the outer one) simply performs a few actions using the result
returned by the first function. Should you populate tables required for the inner function
with test case data for every test scenario when testing the outer function? Goog news you shouldn't.
Simply create a mock for each test scenario and invoke it like a regular inner function.
The mock will bear the same name as your inner function, but will act instead of your real function.

    CREATE OR REPLACE FUNCTION pgconf.time_machine_now()
    RETURNS time
    LANGUAGE sql
    AS $$
        SELECT now()::time;
    $$;

    PERFORM mock_func('pgconf', 'time_machine_now', '()'
        , _return_scalar_value => '13:00'::time);

On the script above you can see how to create a mock for the 'time_machine_now()' function.
In production 'time_machine_now()' will return the current time. In test, if function has been mocked,
it will return 13:00 always. This is a scalar mock.

Another mock you can do is a return set mock with sql string.

    CREATE OR REPLACE FUNCTION pgconf.time_machine_now()
    RETURNS TABLE ( t time )
    LANGUAGE sql
    AS $$
        SELECT now()::time;
    $$;

    PERFORM tap.mock_func('pgconf', 'time_machine_now', '()'
        , _return_set_value => 'select ''13:00''::time as t');

 And my favorite case is

 	PREPARE mock_time_machine_now AS SELECT '14:00'::time AS t;
    PERFORM tap.mock_func('pgconf', 'time_machine_now', '()'
        , _return_set_value => 'mock_time_machine_now');

### `mock_func()` ###

    PERFORM mock_func( :_func_schema, :_func_name, :_func_args, _return_scalar_value );
    PERFORM mock_func( :_func_schema, :_func_name, :_func_args, _return_set_value );
    PERFORM mock_func( :_func_schema, :_func_name, :_func_args );

**Parameters**

`:_func_schema`
: Text. This is the schema where your function is declared. Required.

`:_func_name`
: Text. Function name. Required.

`:_func_args`
: Text. PG supports something similar to polymorphism. That’s why you always have to provide
a specific signature. This way PG will be able to find the function you want to mock.
If there are no parameters, just give '()'.
But if your function has some parameters, you must specify them as follows:
(_int_param int, _text_param text = null, _ts_param = now()).
The simplest way to find correct signature of your function is to call get_routine_signature. It is required.

':_return_scalar_value'
: Text. Some scalar value that your mock have to return in test context. Optional. Default NULL.
Obviously, you have to provide either '_return_set_value' or '_return_scalar_value'.

':_return_set_value'
: Text. Some SQL code forming a dataset that your mock should return in text context.
You may provide a name for a prepared statement. There is a convention to name a prepared statement
using the following pattern: 'mock_my_dataset'. Optional. Default NULL.
Obviously, you have to provide either '_return_set_value' or '_return_scalar_value'.

### `get_routine_signature()` ###

    PERFORM get_routine_signature( :_routine_schema, :_routine_name );
    PERFORM get_routine_signature( :_routine_name );

**Parameters**

`:_routine_schema`
: Text. This is the schema where your routine is declared. Required.

`:_func_name`
: Text. Routine name. Required.

The simple way to find out how PostgreSQL stores the signature of your routine.
Use this function to select at least the arguments with defaults ('args_with_defs') to pass this value to 'mock_func'.

### `mock_view()` ###

    PERFORM mock_func( :_view_schema, :_view_name, :_return_set_sql );

**Parameters**

`:_view_schema`
: Text. This is the schema where your view is declared. Required.

`:_view_name`
: Text. View name. Required.

`:_return_set_sql`
: Text. Some SQL code forming a dataset that your mock should return in text context. Required.

Creates a mock replacement for a real view. See more details about mocking above regarding the 'mock_func' function.

Assert to controls count of calls
---------------------------------

### `call_count()` ###

    SELECT call_count( :_call_count, :_func_schema, :_func_name, :_func_args );

To be able to gather a count on function calls, please ensure that the track_functions setting is set to 'all'.

**Parameters**

`:_call_count`
: Int. How many calls you are expecting. Required.

`:_func_schema`
: Text. This is the schema where your function is declared. Required.

`:_func_name`
: Text. Function name. Required.

`:_func_args`
: Text. PG supports something similar to polymorphism. That’s why you always have to provide
a specific signature. This way PG will be able to find the function you want to mock.
If there are no parameters, just give '()'.
But if your function has some parameters, you must specify them as follows:
(_int_param int, _text_param text = null, _ts_param = now()). It is required.

Helping functions
-----------------

### `print_table_as_json()` ###

The greatest feature of pgTap is that every test run happens within its own transaction. That's awesome,
but it complicates tracking what's happening internally. Therefore, by calling the 'print_table_as_json'
function, you'll be able to see what data was present in a table (or query) at the time the test was running.

**Parameters**

`:_table_schema`
: Text. This is the schema where your table is declared. Required.

`:_table_name`
: Text. Table name. Required.

In the current version, all we need to do is create a table using some SQL statements in a certain schema
and pass the table and schema names to the function. The function will then issue a 'RAISE NOTICE' command
containing SQL code that you can copy-paste and execute. The result will appear as a regular table.
If you work in DBeaver look result of 'RAISE NOTICE' command in Output window.

### `print_query_as_json()` ###

It performs precisely the same action as 'print_table_as_json', except you don't have to create a table.
Simply prepare a statement and supply its name to the function.
It's a great idea that you can inspect any data you're working with during testing.
Simply construct a query returning your variables, settings, or any other relevant information,
and output them via the 'print_query_as_json' function.

**Parameters**

`:_statements`
: Text. This is the name of the prepared statement whose data you're looking to explore. Required.

### `drop_prepared_statement()` ###

Any prepared statement is a session-level object. Thus, if you reuse the same names across tests,
similar to my approach, you must remove previously created prepared statements before you can use it again.
It's advisable to leverage the 'setup' and 'teardown' features provided by pgTap.

**Parameters**

`:_statements`
: Array of text. Those are names of the prepared statements you want to drop. Required.

Compose Yourself
================

So, you've been using pgTAP for a while, and now you want to write your own
test functions. Go ahead; I don't mind. In fact, I encourage it. How? Why,
by providing a function you can use to test your tests, of course!

But first, a brief primer on writing your own test functions. There isn't much
to it, really. Just write your function to do whatever comparison you want. As
long as you have a boolean value indicating whether or not the test passed,
you're golden. Just then use `ok()` to ensure that everything is tracked
appropriately by a test script.

For example, say that you wanted to create a function to ensure that two text
values always compare case-insensitively. Sure you could do this with `is()`
and the `LOWER()` function, but if you're doing this all the time, you might
want to simplify things. Here's how to go about it:

    CREATE OR REPLACE FUNCTION lc_is (text, text, text)
    RETURNS TEXT AS $$
    DECLARE
        result BOOLEAN;
    BEGIN
        result := LOWER($1) = LOWER($2);
        RETURN ok( result, $3 ) || CASE WHEN result THEN '' ELSE E'\n' || diag(
               '    Have: ' || $1 ||
            E'\n    Want: ' || $2;
    ) END;
    END;
    $$ LANGUAGE plpgsql;

Yep, that's it. The key is to always use pgTAP's `ok()` function to guarantee
that the output is properly formatted, uses the next number in the sequence,
and the results are properly recorded in the database for summarization at
the end of the test script. You can also provide diagnostics as appropriate;
just append them to the output of `ok()` as we've done here.

Of course, you don't have to directly use `ok()`; you can also use another
pgTAP function that ultimately calls `ok()`. IOW, while the above example
is instructive, this version is easier on the eyes:

    CREATE OR REPLACE FUNCTION lc_is ( TEXT, TEXT, TEXT )
    RETURNS TEXT AS $$
         SELECT is( LOWER($1), LOWER($2), $3);
    $$ LANGUAGE sql;

But either way, let pgTAP handle recording the test results and formatting the
output.

Testing Test Functions
----------------------

Now you've written your test function. So how do you test it? Why, with this
handy-dandy test function!

### `check_test()` ###

    SELECT check_test( :test_output, :is_ok, :name, :want_description, :want_diag, :match_diag );
    SELECT check_test( :test_output, :is_ok, :name, :want_description, :want_diag );
    SELECT check_test( :test_output, :is_ok, :name, :want_description );
    SELECT check_test( :test_output, :is_ok, :name );
    SELECT check_test( :test_output, :is_ok );

**Parameters**

`:test_output`
: The output from your test. Usually it's just returned by a call to the test
  function itself. Required.

`:is_ok`
: Boolean indicating whether or not the test is expected to pass. Required.

`:name`
: A brief name for your test, to make it easier to find failures in your test
  script. Optional.

`:want_description`
: Expected test description to be output by the test. Optional. Use an empty
  string to test that no description is output.

`:want_diag`
: Expected diagnostic message output during the execution of a test. Must
  always follow whatever is output by the call to `ok()`. Optional. Use an
  empty string to test that no description is output.

`:match_diag`
: Use `matches()` to compare the diagnostics rather than `:is()`. Useful for
  those situations where you're not sure what will be in the output, but you
  can match it with a regular expression.

This function runs anywhere between one and three tests against a test
function. At its simplest, you just pass in the output of your test function
(and it must be one and **only one** test function's output, or you'll screw
up the count, so don't do that!) and a boolean value indicating whether or not
you expect the test to have passed. That looks something like this:

    SELECT * FROM check_test(
        lc_eq('This', 'THIS', 'eq'),
        true
    );

All other arguments are optional, but I recommend that you *always* include a
short test name to make it easier to track down failures in your test script.
`check_test()` uses this name to construct descriptions of all of the tests it
runs. For example, without a short name, the above example will yield output
like so:

    not ok 14 - Test should pass

Yeah, but which test? So give it a very succinct name and you'll know what
test. If you have a lot of these, it won't be much help. So give each call
to `check_test()` a name:

    SELECT * FROM check_test(
        lc_eq('This', 'THIS', 'eq'),
        true,
        'Simple lc_eq test',
    );

Then you'll get output more like this:

    not ok 14 - Simple lc_test should pass

Which will make it much easier to find the failing test in your test script.

The optional fourth argument is the description you expect to be output. This
is especially important if your test function generates a description when
none is passed to it. You want to make sure that your function generates the
test description you think it should! This will cause a second test to be run
on your test function. So for something like this:

    SELECT * FROM check_test(
        lc_eq( ''this'', ''THIS'' ),
        true,
        'lc_eq() test',
        'this is THIS'
    );

The output then would look something like this, assuming that the `lc_eq()`
function generated the proper description (the above example does not):

    ok 42 - lc_eq() test should pass
    ok 43 - lc_eq() test should have the proper description

See how there are two tests run for a single call to `check_test()`? Be sure
to adjust your plan accordingly. Also note how the test name was used in the
descriptions for both tests.

If the test had failed, it would output a nice diagnostics. Internally it just
uses `is()` to compare the strings:

    # Failed test 43:  "lc_eq() test should have the proper description"
    #         have: 'this is this'
    #         want: 'this is THIS'

The fifth argument, `:want_diag`, which is also optional, compares the
diagnostics generated during the test to an expected string. Such diagnostics
**must** follow whatever is output by the call to `ok()` in your test. Your
test function should not call `diag()` until after it calls `ok()` or things
will get truly funky.

Assuming you've followed that rule in your `lc_eq()` test function, see what
happens when a `lc_eq()` fails. Write your test to test the diagnostics like
so:

    SELECT * FROM check_test(
        lc_eq( ''this'', ''THat'' ),
        false,
        'lc_eq() failing test',
        'this is THat',
        E'    Want: this\n    Have: THat
    );

This of course triggers a third test to run. The output will look like so:

    ok 44 - lc_eq() failing test should fail
    ok 45 - lc_eq() failing test should have the proper description
    ok 46 - lc_eq() failing test should have the proper diagnostics

And of course, it the diagnostic test fails, it will output diagnostics just
like a description failure would, something like this:

    # Failed test 46:  "lc_eq() failing test should have the proper diagnostics"
    #         have:     Have: this
    #     Want: that
    #         want:     Have: this
    #     Want: THat

If you pass in the optional sixth argument, `:match_diag`, the `:want_diag`
argument will be compared to the actual diagnostic output using `matches()`
instead of `is()`. This allows you to use a regular expression in the
`:want_diag` argument to match the output, for those situations where some
part of the output might vary, such as time-based diagnostics.

I realize that all of this can be a bit confusing, given the various haves and
wants, but it gets the job done. Of course, if your diagnostics use something
other than indented "have" and "want", such failures will be easier to read.
But either way, *do* test your diagnostics!

Compatibility
=============

Here are some notes on how pgTAP is built for particular versions of
PostgreSQL. This helps you to understand any side-effects. To see the specifics
for each version of PostgreSQL, consult the files in the `compat/` directory in
the pgTAP distribution.

11 and Up
---------

No changes. Everything should just work.

10 and Down
-----------
*   The stored procedure-testing funtions are not available, because stored
    procedures were not introduced until 11.

9.6 and Down
------------
* The partition-testing functions are not available, because partitions were
  not introduced until 10.

9.4 and Down
------------
* lives_ok() and throws_ok() will not trap ASSERT_FAILURE, since asserts do not
  exist prior to 9.5.

9.2 and Down
------------
* Lacks full automated testing. Recommend using 9.4 or higher.
* Diagnostic output from `lives_ok()` and xUnit function exceptions will not
  include schema, table, column, data type, or constraint information, since
  such diagnostics were not introduced until 9.3.

9.1 and Down
------------
* Lacks full automated testing. Recommend using 9.4 or higher.
* Diagnostic output from `lives_ok()` and xUnit function exceptions will not
  error context or details, since such diagnostics were not introduced until
  9.2.

9.0 and Down
------------
No longer supported.

Metadata
========

Public Repository
-----------------

The source code for pgTAP is available on
[GitHub](https://github.com/theory/pgtap/). Please feel free to fork and
contribute!

Mail List
---------

Join the pgTAP community by subscribing to the
[pgtap-users mail list](https://groups.google.com/forum/#!forum/pgtap-users).
All questions, comments, suggestions, and bug reports are welcomed there.

Author
------

[David E. Wheeler](https://justatheory.com/)

Credits
-------

* Michael Schwern and chromatic for Test::More.
* Adrian Howard for Test::Exception.

Copyright and License
---------------------

Copyright (c) 2008-2023 David E. Wheeler. Some rights reserved.

Permission to use, copy, modify, and distribute this software and its
documentation for any purpose, without fee, and without a written agreement is
hereby granted, provided that the above copyright notice and this paragraph
and the following two paragraphs appear in all copies.

IN NO EVENT SHALL DAVID E. WHEELER BE LIABLE TO ANY PARTY FOR DIRECT,
INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, INCLUDING LOST
PROFITS, ARISING OUT OF THE USE OF THIS SOFTWARE AND ITS DOCUMENTATION, EVEN
IF DAVID E. WHEELER HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

DAVID E. WHEELER SPECIFICALLY DISCLAIMS ANY WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
PARTICULAR PURPOSE. THE SOFTWARE PROVIDED HEREUNDER IS ON AN "AS IS" BASIS,
AND DAVID E. WHEELER HAS NO OBLIGATIONS TO PROVIDE MAINTENANCE, SUPPORT,
UPDATES, ENHANCEMENTS, OR MODIFICATIONS.
