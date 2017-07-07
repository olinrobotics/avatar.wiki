### __template argument 1 is invalid, vectors__

* std::vector requires elements to be [Copy Assignable](http://en.cppreference.com/w/cpp/concept/CopyAssignable), [ref]()
* make sure the type stored in the vector is a valid type (using the correct namespace and all)
* ex// `std::vector<dlib::rectangle> faces = detector(cimg);`
instead of
`std::vector<rectangle> faces = detector(cimg);`

## Reference
* [dlib documentation](http://dlib.net/python/index.html#)

__Last edited by Sophia Nielsen on 7/7/2017__