# `WordPlay` 库的单元测试类

```ruby
class TestWordPlay < Minitest::Test
```

## 测试多个句子块能否被正确拆分为单个单词

```ruby
def test_sentences
  assert_equal(["a", "b", "c d", "e f g"], "a. b. c d. e f g.".sentences)
  test_text = %q{Hello. This is a test
of sentence separation. This is the end
of the test.}
  assert_equal("This is the end of the test", test_text.sentences[2])
end
```

## 测试句子中的单词能否被正确拆分为不同的单词

```ruby
def test_words
  assert_equal(%w{this is a test}, "this is a test".words)
  assert_equal(%w{these are mostly words}, "these are, mostly, words".words)
end
```

## 测试能否根据输入选出正确的句子

```ruby
def test_sentence_choice
  assert_equal('This is a great test',
    WordPlay.best_sentence(['This is a test',
                            'This is another test',
                            'This is a great test'],
                           %w{test great this}))
  assert_equal('This is a great test',
    WordPlay.best_sentence(['This is a great test'],
                           %w{still the best}))
end
```

## 测试 `switch_pronouns` 能否切换基础人称代词

```ruby
def test_basic_pronouns
  assert_equal("i am a robot", WordPlay.switch_pronouns("you are a robot"))
  assert_equal("you are a person", WordPlay.switch_pronouns("i am a person"))
  assert_equal("i love you", WordPlay.switch_pronouns("you love me"))
end
```