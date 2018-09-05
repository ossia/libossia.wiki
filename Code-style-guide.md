# Cosmetics

* Indentation : 2 spaces.
* Classes & structs naming : `lower_case_with_underscores`.
* Files naming : `like_this.hpp`, `like_that.cpp`.
* Public member naming : `lowerCase`.
* Private member naming : `m_lowerCase`.

* [A Qt Creator code style XML file is available in the repository](https://raw.githubusercontent.com/OSSIA/libossia/master/Documentation/qt-creator-codestyle.xml)
* [clang-format is supported](https://github.com/OSSIA/libossia/blob/master/.clang-format)

# General 

* Use [modern C++ features](https://isocpp.org/get-started) where it makes sense and makes the code cleaner.
* Try to use value semantics and pass-by-reference most of the time.
* Try to limit the use of pointers, when it is necessary use `std::unique_ptr` unless a problem specifically calls for `std::shared_ptr`.
* Try to limit inheritance, and especially the use of virtual functions.
* If a virtual function makes sense, don't forget to : 
  * Make the destructor virtual.
  * Put the destructor implementation in a .cpp file.
* Use [`variant`](http://eggs-cpp.github.io/variant/) for closed polymorphism (when you know all the types from the beginning).
* Use [`string_view`](http://en.cppreference.com/w/cpp/experimental/basic_string_view) when a function works on strings without storing them, and use `std::string` for storing.
* Use [`optional`](http://en.cppreference.com/w/cpp/utility/optional) when parsing something or when a function may not always yield a result.

