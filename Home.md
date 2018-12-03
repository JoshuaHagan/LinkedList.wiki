# CodeDesign and Data Structures

# Requirements

## Description of Problem

- **Name:** LinkedList
-  - **Problem Statement:** Make a List that can link a bunch of items together.
-  - **Problem Specification:** 
        -  pushfront(value) - add a new value to the front of the list
        -  pushBack(value) - add a new value to the end of the list
        -  insert(iterator, value) - add a new value one-past the specified iterator location
        - begin() - return an iterator to the first element
        - end() - return an iterator to a null element
        - first() - return the first elements by value, assert if no elements
        - last() - return the last elements by value, asset if no elements
        - count() - return how many elements exists in the list
        - erase(iterator) - remove an element by its iterator
        - remove(value) - remove all elements with matching value
        - popBack() - remove the last element
        - popFront() - remove the first element
        - empty() - return a Boolean, true if the list is empty, false otherwise
        - clear() - remove all elements from the list

- **Input Information:**
    - N/A
- **Input Item:**
    - N/A

- **Output Information:**
    - N/A

- **User Interface Information:**
    - N/A

# Design

### II. 1 System Architecture

### II. 2 User Interface

### II. 3 Object Information
-  **Name:** linkedListType
-  **Description:** Called the list that is being implement
    - **Base Class:** N/A
    - **Class Attributes:** 
        - **Name:** Count
            - **Description:** Count the amount of items in the list
            - **Type:** int
            - **Range:** Any amount of values
    - **Class Operations:**
        - **prototype:** isEmptyList();
            - **Description:** Check see if the List is empty or not
            - **Pre-Conditions:** A check is created
            - **Post-Conditions:** check the LinkedList and see if it empty
            - **Visibility:** Public

        - **prototype:** print();
            - **Description:** Print out into the console
            - **Pre-Conditions:** Stuff shows in the console
            - **Post-Conditions:** Print out the list into the console
            - **Visibility:** Public
         - **prototype:** length();
            - **Description:** Get the length of the list that is being created
            - **Pre-Conditions:** A certain length is created
            - **Post-Conditions:** Set a length for the list
            - **Visibility:** Public
         - **prototype:** destoryList();
            - **Description:** Delete stuff out of the list
            - **Pre-Conditions:** A check is created
            - **Post-Conditions:** delete stuff out of the list
            - **Visibility:** Public
         - **prototype:** front();
            - **Description:** make a front in the list
            - **Pre-Conditions:** a front is created
            - **Post-Conditions:** make the start of the list
            - **Visibility:** Public
         - **prototype:** back();
            - **Description:** make a back in the list
            - **Pre-Conditions:** a back is created
            - **Post-Conditions:** make the end of the list
            - **Visibility:** Public
         - **prototype:** search();
            - **Description:** create a search function for the list
            - **Pre-Conditions:** a search is created
            - **Post-Conditions:** Search through the list
            - **Visibility:** Public
         - **prototype:** insertFirst();
            - **Description:**  create a insertFirst function
            - **Pre-Conditions:** A insertfirst is created
            - **Post-Conditions:** Allow you to insert something first in the list
            - **Visibility:** Public
         - **prototype:** insertLast();
            - **Description:** create a insertLast function
            - **Pre-Conditions:** A insertLast is created
            - **Post-Conditions:** Allow you to insert something last in the list
            - **Visibility:** Public
         - **prototype:** deleteNode();
            - **Description:** A deleteNode function is created
            - **Pre-Conditions:** deleteNode check the node and delete them
            - **Post-Conditions:** Allow the list to delete the node from the list
            - **Visibility:** Public

## III. Source Code
```c++
#pragma once
#include "Iterator.h"

template <class Type>
class linkedListType
{
protected:
	int count;
	nodeType<Type>* first;
	nodeType<Type>* last;

public:
	virtual const linkedListType<Type>& operator = (const linkedListType<Type>&);
	void initializeList();
	//Keeps it own variables from being modified.
	 bool isEmptyList() const;
	void print() const;
	 int length() const;
	 void destroyList();
	 Type front() const;
	 Type back() const;
	virtual bool search(const Type&) const = 0;
	virtual void insertFirst(const Type&) = 0;
	virtual void insertLast(const Type&) = 0;
	virtual void deleteNode(const Type&) = 0;
	 linkedListIterator<Type> begin();
	 linkedListIterator<Type> end();
	 linkedListType();
	 linkedListType(const linkedListType<Type>&);
	 ~linkedListType();
private:
	virtual void copyList(const linkedListType<Type>&);
};

template<class Type>
const linkedListType<Type>& linkedListType<Type>::operator=(const linkedListType<Type>&cnode)
{
	// TODO: insert return statement here
	this->copylist(cnode);
}

template<class Type>
void linkedListType<Type>::initializeList()
{
	count = 0;
	first = nullptr;
	last = nullptr;

}

template<class Type>
bool linkedListType<Type>::isEmptyList() const
{
	return (count == 0);
}

template<class Type>
void linkedListType<Type>::print() const
{
	nodeType<Type>* iterator;
	for (int i = 0; i < iterator; i++)
	{
		   
	}
}

template<class Type>
int linkedListType<Type>::length() const
{
	return 0;
}

template<class Type>
void linkedListType<Type>::destroyList()
{
	count--;
}

template<class Type>
Type linkedListType<Type>::front() const
{
	return n1->info;
}

template<class Type>
Type linkedListType<Type>::back() const
{
	return n2->info;
}

template<class Type>
linkedListIterator<Type> linkedListType<Type>::begin()
{
	return linkedListIterator<Type>(current->first);
}

template<class Type>
linkedListIterator<Type> linkedListType<Type>::end()
{
	return linkedListIterator<Type>(current->last);
}

template<class Type>
linkedListType<Type>::linkedListType()
{
	initializeList();
}

template<class Type>
linkedListType<Type>::linkedListType(const linkedListType<Type>&copy)
{
	List = copy->List;
}

template<class Type>
linkedListType<Type>::~linkedListType()
{
	initializeList();
}

 template<class Type>
 void linkedListType<Type>::copyList(const linkedListType<Type>&copy)
 {
	 linkedListType<Type> *List = new linkedListType<Type>;
	 List = copy->List ;
 }
 ```c++
 #pragma once
#include "node.h"

template <class Type>
class linkedListIterator
{
private:
	nodeType<Type>*current;
public:
	linkedListIterator();
	linkedListIterator(nodeType<Type>*);
	Type operator *();
	linkedListIterator<Type> operator++ ();
	bool operator == (const linkedListIterator<Type>&) const;
	bool operator != (const linkedListIterator<Type>&) const;	
};

template<class Type>
linkedListIterator<Type>::linkedListIterator()
{
	current = nullptr;
}

template<class Type>
linkedListIterator<Type>::linkedListIterator(nodeType<Type>*Node)
{
	current = Node;
}

template<class Type>
Type linkedListIterator<Type>::operator*()
{
	return current->info;
}

template<class Type>
linkedListIterator<Type> linkedListIterator<Type>::operator++()
{
	current = current->link;
	return *this;
}

template<class Type>
bool linkedListIterator<Type>::operator==(const linkedListIterator<Type>&that) const
{
	return current == that.current;
}

template<class Type>
bool linkedListIterator<Type>::operator!=(const linkedListIterator<Type>&dot) const
{
	return current != dot.current;
}
```c++
#pragma once
#include "LinkedList.h"

template <class R>
class InsertingList:linkedListType<R>
{
public:
	void insertFirst(const R&)  override;
	void insertLast(const R&)   override;
	void deleteNode(const R&)  override;
	void search(const R&)  override;
};

template<class R>
 void InsertingList<R>::insertFirst(const R & n3)
{
	 nodeType <R> * n5 = new nodeType<R>;
	 n5->info = n5;	
	 n5->link = this->first;
	this->first = n5->link;
}

 template<class R>
  void InsertingList<R>::insertLast(const R & n4)
 {
	  nodeType <R> * n6 = new nodeType<R>;
	  n6->info = n6;
	  n6->link = this->last;
	  this->last = n6->link;
 }

  template<class R>
  void InsertingList<R>::deleteNode(const R &node)
  {  
	   nodeType<Type>* ptr = first;
	   nodeType<Type>* tail = ptr;
	   while (ptr->info != dnode)
	   {
		   tail = ptr;
		   ptr = ptr->link;
	   }
	   tail->link = ptr->link;
	   delete ptr;
  }
   //Move if ptr.info != dnode
   //	tail = ptr
   //	ptr = ptr.link
   //else
   //	tail.link = ptr.link
   //	delete ptr
   //	return
  template<class R>
  void InsertingList<R>::search(const R &snode)
  {
	  nodeType<Type>* ptr = first;
	  nodeType<Type>* tail = ptr;
	  while (ptr->info != snode)
	  {
		  tail = ptr;
		  ptr = ptr->link;
	  }
	  tail->link = ptr->link;

	  return true;
  }
```c++
#pragma once
#include "LinkedList.h"

template <class M>
class CheckList:linkedListType<M>
{
	bool isEmptyList() override;
	void print() override;
	int length() override;
	void destroyList() override;
};
template<class M>
 bool CheckList<M>::isEmptyList()
{
	return false;
}
 
 template<class M>
  void CheckList<M>::print()
 {
 }

  template<class M>
   int CheckList<M>::length()
  {
	  return 0;
  }

   template<class M>
    void CheckList<M>::destroyList()
   {
   }
   ```c++
   #include "LinkedList.h"
#include "InsertingList.h"
#include "node.h"
#include "Iterator.h"

int main()
{
	/*nodeType<int>*n1 = new nodeType<int>;
	nodeType<int>*n2 = new nodeType<int>;
	n1->info = 2;
	n2->info = 3;
	n1->link = n2;
	n2->link = nullptr;
	linkedListIterator<int> iterate (n1);
	++iterate;
	int why = *iterate;*/

	nodeType<int>* n1 = new nodeType<int>{ 2 };
	nodeType<int>* n2 = new nodeType<int>{ 4 };
	nodeType<int>* n3 = new nodeType<int>{ 8 };
	nodeType<int>* n4 = new nodeType<int>{ 12 };




	system("pause");
}