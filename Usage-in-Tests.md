First import the Helpers:

```ex
import TestSelector.TestHelpers
```

#### find_test_element()

These helpers work similar as [`find_element/3`](https://hexdocs.pm/hound/Hound.Helpers.Page.html#find_element/3) in that they return a [`Hound.Element`](https://hexdocs.pm/hound/Hound.Element.html).  
You need to provide (or pipe) a View or Cell, with an optional `name` and `value`.

```ex
find_test_element(view_or_cell)
find_test_element(view_or_cell, name)
find_test_element(view_or_cell, name, value)
```

#### test_element_value()

```ex
test_element_value(Hound.Element)
```

#### test_element_value?()

```ex
test_element_value?(Hound.Element, value)
```

### Examples:

```ex
assert find_test_element(UserListCell)
assert find_test_element(UserListCell, "add-user")
assert find_test_element(UserListCell, "user", user.id)

find_test_element(UserView, "add-user-link")
|> click()
```

```ex
element = find_element(:id, "example")
assert test_element_value(element) == to_string("value")
assert test_element_value?(element, "value")
```