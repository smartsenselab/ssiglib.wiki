# Disclaimer
If you haven't followed the [how to contribute](how-to-contribute) guide We suggest you go back there.

This Page focus on how one can create a new Descriptor class and contribute it to the library.

# Initial steps
First of all we advise you to use the class creations script in the scripts folder of the library. You can use it like from your terminal, assuming you have python installed, if not get it [here](https://www.python.org/downloads/) :

    >>python scripts/ssig_class_generate.py  -m descriptors -n NewDescriptor -t new_descriptor -f new_descriptor

What this line does is that it receives the name of the module you are creating the class, passed through the -m option,the name of the class passed by -n option, the name of the test file, which is optional, passed by the -t option, and the name of the file where you will edit the class passed by the -f option.

This will create a header file named new_descriptor.hpp under "modules/descriptors/include/", a source file new_descriptor.cpp in "modules/descriptors/src/" and a test source file test_new_descriptor.cpp in "modules/descriptors/test/".

# Editing the files
## The Interface: Header Files
### First
Run the cmake as instructed in the [how to contribute](how-to-contribute) page. It will include the new files in your project.
### Back to Business
This is the include file created by the script
```c++
#ifndef _SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_
#define _SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_

namespace ssig {
class NewDescriptor {
 public:
  NewDescriptor(void);
  virtual ~NewDescriptor(void);
  NewDescriptor(const NewDescriptor& rhs);
  NewDescriptor& operator=(const NewDescriptor& rhs);

 private:
  // private members
};
}  // namespace ssig
#endif  // !_SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_
```

We need to add a include for two files:
```c++
#include "descriptors_defs.hpp"
#include "descriptor_2d.hpp" 
```
These files contains definition for the Base 2D Descriptor class and definitions needed for the descriptors, such as the, DESCRIPTORS_EXPORT, Export Macro required in visual studio.

Next, we need to make our new descriptor inherits from the base class, modify your include file to this:

```c++
#ifndef _SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_
#define _SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_

#include "descriptors_defs.hpp"
#include "descriptor_2d.hpp"

namespace ssig {
class NewDescriptor : public Descriptor2D{
 public:
  NewDescriptor(void);
  virtual ~NewDescriptor(void);
  NewDescriptor(const NewDescriptor& rhs);
  NewDescriptor& operator=(const NewDescriptor& rhs);

 private:
  // private members
};
}  // namespace ssig
#endif  // !_SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_
```

### Implementing abstract methods

After inheriting, we are left with a few missing abstract methods from the base class which we must implement and also, the Constructors must be changed to comply with the base class.
This is the final code we should have after making these modifications:

```c++
#ifndef _SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_
#define _SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_

#include "descriptors_defs.hpp"
#include "descriptor_2d.hpp"

namespace ssig {
class NewDescriptor : public Descriptor2D{
 public:
  NewDescriptor(const cv::Mat& input);
  NewDescriptor(const NewDescriptor& rhs);
  NewDescriptor(const cv::Mat& input, const NewDescriptor& descriptor);
  virtual ~NewDescriptor(void) = default;
  

protected:
  void read(const cv::FileNode& fn) override;
  void write(cv::FileStorage& fs) const override;
  void beforeProcess() override;
  void extractFeatures(const cv::Rect& patch, cv::Mat& output) override;
private:
  // private members
};
}  // namespace ssig
#endif  // !_SSIG_DESCRIPTORS_NEW_DESCRIPTOR_HPP_
```
First:
### The Constructors 
Descriptors in the SSIGLib are couple with the image
* `` NewDescriptor(const cv::Mat& input)`` This construct receives the image which features are goint to be extracted from.
*  ``NewDescriptor(const NewDescriptor& descriptor)`` This construct receives another descriptor of the same kind to copy its parameters. When using this descriptor, it will use the same image as the parameter, you can change it with setData.
*  ``NewDescriptor(const cv::Mat& input, const NewDescriptor& descriptor)`` This descriptor is a combination of the two listed above.
### Persistence
The read and write methods are inherited from Algorithm and should be use to control persistence of your descriptor, if you do not intend to use persistence you can leave their implementation blank.

### Pre-Processing and extraction
*  `void beforeProcess() override;` The beforeProcess is reserved to make pre-processing in the image, use it to make calculations that affects the whole image and that does not need to be done for it patch of the image the features are gonna be extracted from. This method is fired once before actually extracting features, unless a new image is set by the `void setData(const cv::Mat& img);` method
*   `void extractFeatures(const cv::Rect& patch, cv::Mat& output) override;` This method receives a rect that represents a patch in the image which will have its features extracted and stored in the output parameter passed by reference.

### Wrap-Up for interfaces
That's it for the interface, next we will walk in the details of the implementation.

##Implementation: the  cpp file
In the Implementation file we need to give a body to the methods in the header file.
The initial stub would look like this:
```c++
#include "descriptors/new_descriptor.hpp"

namespace ssig {
  NewDescriptor::NewDescriptor(const cv::Mat& img) : Descriptor2D(img) {}

  NewDescriptor::NewDescriptor(const cv::Mat& img,
    const NewDescriptor& descriptor) :
    Descriptor2D(img, descriptor) {}

  NewDescriptor::NewDescriptor(const NewDescriptor& rhs) : Descriptor2D(rhs) {}

  void NewDescriptor::read(const cv::FileNode& fn) {
    // Empty
  }

  void NewDescriptor::write(cv::FileStorage& fs) const {
    // Empty
  }

  void NewDescriptor::beforeProcess() {}

  void NewDescriptor::extractFeatures(const cv::Rect& patch, cv::Mat& output) {}

}  // namespace ssig

```

You should make sure to call the constructor of the super class as seen in the stub.
Aside from it, in the constructors that receive another Descriptor as parameters, you should also call the getters and setters of your class to copy the parameters of the passed object to your object, which is, after all, the purpose of the constructor. An example of this can be seen in the following stub for the LBP Descriptor:
```c++
  LBP::LBP(const LBP& rhs) : Descriptor2D(rhs) {
  setKernel(rhs.getKernel());
}
```
It has only the Kernel Parameter, but you should do something of the sort for each of your Descriptor's parameters.

In the beforeProcess method you work in the descriptor image which can be accessed by the mImage member of Descriptor2D. An example of usage of this method is in the computing of integral images in the HOG Descriptor, converting the imageSpace , calculating filters on the image, borders, and so on.

In the extractFeatures method the goal is to compute the features for the patch and store it in the output argument.

#TODO Testing