# Protector and Strong Parameters

Protector comes with Strong Parameters integration allowing you to use predefined protection scopes within your controllers to avoid code duplication and security scopes spreading. So when you assign protected parameters to a restricted entity, Protector automatically permits values that are white-listed.

## Example

```ruby
class Foo
  protect
    can :create, :foo
    can :update, :bar
  end
end
```

Here's what going to happen at controller level:

---

Works fine since `foo` is automatically permitted:

```ruby
params.inspect # => {:foo => true}
Foo.create!(params)
```
---

Protector distracts creation from updating and only permits fields that are really suitable keeping it safe. Strong Parameters will raise exception cause `bar` is not allowed for creation:

```
params.inspect # => {:foo => true, :bar => false}
Foo.create!(params)
```

---

Works fine combining manual and automatic permitting  

```
params.inspect # => {:foo => true, :bar => false}
Foo.create!(params.permit(:bar))
```