
## I. Requirements

### I. 1 Description of Problem

- **Name:** Hashing

- **Problem Statement:** map amount of data of value with a fixed length

- **Problem Specifications:** "Complete the hashing table tutorial"

- **I. 2 Input Information:**
    - N/A

- **I. 3 Output Information:**
    - N/A

- **I. 4 User Interface Information:**
    - N/A


# II. Design

# II. 1 System Architecture

### II. 3 Object Information

- Class
    - **Name:** Hashfunction
    - **Description:**  maps an arbitrary amount of data to a value with a fixed length
    - **Base Class:** N/A
    - **Class Attributes:**
        - **Name:** HashFunc();
            - **Description:** the basic addition for hash
            - **Type:** typedef
            - **Range:** limit that is set
        - **Name:** badHash();
            - **Description:** set length for the badhash
            - **Type:** int
            - **Range:** Any amount
        - **Name:** HashFunction::hash()
            - **Description:** helper to access a default hash function
            - **Type:** int
            - **Range:** Any amount
    - **Class Operations:**
        - **prototype:** HashFunc();
            - **Description:** the basic addition for hash
            - **Pre-Conditions:** set the addition for the hash function
            - **Post-Conditions:** N/A
            - **Visibility:** Public
        - **prototype:** badHash();
            - **Description:** get the length of the data for the hash
            - **Pre-Conditions:** a helper to access a default hash function
            - **Post-Conditions:** N/A
            - **Visibility:** Public
        - **prototype:** HashFunc();
            - **Description:** immplementation of a basic addition hash
            - **Pre-Conditions:** Set the math for the hash
            - **Post-Conditions:** N/A
            - **Visibility:** Public

## III. Source Code
```c++
#pragma once
#include <functional>

namespace HashFunction
{
	typedef std::function< unsigned int(const char*, unsigned int)> HashFunc;
	//implementation of a basic addition hash
	unsigned int badHash(const char* data, unsigned int length);
	//Add your functions here
	unsigned int hash(const char* data, unsigned int length);
	//a helper to access a default hash function
	static HashFunc;
}

```c++
#pragma once

template<typename KeyType, typename T>
class HashTable
{
public:
	HashTable(unsigned int size)
		:m_size(size), m_data(new T[size]) {}
	~HashTable() { delete[] m_data; }

	T& operator [] (const KeyType& key) 
	{
		auto hashedKey = hash(key) % m_size;
		return m_data[hashedKey];
	}

	const T& operator [] (cosnt KeyType& key) const
	{
		auto hasedKey = hash(key) % m_size;
		return m_data[hashedKey]
	}
private:
	//ideally this would be a std::function
	// specified as a template parameter
	unsigned int hashFunction(const KeyType& key);

	T* m_data;
	unsigned int m_size;
};
```c++
#include "HashFunction.h"
#include "HashTable.h"

unsigned int HashFunction::badHash(const char * data, unsigned int length)
{
	unsigned int hash = 0;
	for (unsigned int i = 0; i < length; ++i)
		hash += data[i];
	return hash;
}

unsigned int HashFunction::hash(const char * data, unsigned int length)
{
	unsigned int hash = 100;
	for (unsigned int i = 0; i < length; ++i)
	{
		hash += data[i];
		return hash;
	}
}

int main()
{

}
```c++