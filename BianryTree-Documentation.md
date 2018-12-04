
## I. Requirements

### I. 1 Description of Problem

- **Name:** BinaryTree

- **Problem Statement:** Create a BinaryTree that can insert a new value, find a value, and remove a value from the tree.

- **Problem Specifications:** 
    - The tutorial for the session on Binary Trees walks through the creation of a Linked Binary Tree class (in which pointers are used to store the left and right branches).

    - For this assessable task you may either complete the Linked Binary Tree class that you started in this tutorial or create an Arrayed Binary Tree (which is also briefly mentioned in this tutorial).

    - Your Binary Tree class must include functions for inserting a new value, finding a value, and removing a value from the tree.

    - The Binary Tree class should be contained in its own source files (i.e., it is not appropriate to write your entire program within main.cpp)

    - You will also need to create a program to visualize and test your binary tree. The program must allow the user to insert and remove values from the tree, and display all values in the tree.

    - You are free to incorporate other elements or add additional features as you see fit.

### **I. 2 Input Information:**
-   N/A

### **I. 3 Output Information:**
-   The BinaryTree will be able to show a values being insert, remove, and find the node

### **I. 4 User Interface Information:** 
- N/A

## **II. Design:**

### **II. 1 System Architecture:**

### **II. 2 User Interface:**

### **II. 3 Object Information:**

- Class
    - **Name:** TreeNode
    - **Description:** Set to get the nodes for the right and left
    - **Base Class:** N/A
    - **Class Attributes:**
        - **Name:** m_value 
            - **Description:** get any value u need 
            - **Type:** int
            - **Range:**  any amount
        - **Name:** m_left
            - **Description:** set the left for the tree
            - **Type:** TreeNode*
            - **Range:** N/A
        - **Name:** m_right
            - **Description:** set the right for the tree
            - **Type:** TreeNode*
            - **Range:** N/A
    - **Class Operations:**
        - **prototype:** TreeNode();
            - **Description:** Constructor
            - **Pre-Conditions:** Set the Node to be use
            - **Post-Conditions:** Make the Node usable
            - **Visibility:** Public
         - **prototype:** ~TreeNode(); 
            - **Description:** de-constructor
            - **Pre-Conditions:** just set a de-constructor for TreeNode
            - **Post-Conditions:** N/A
            - **Visibility:** Public
         - **prototype:** hasLeft();
            - **Description:** give the tree a left 
            - **Pre-Conditions:**left instance is created
            - **Post-Conditions:** make the tree have a left side 
            - **Visibility:** Public
       - **prototype:** hasRight();
            - **Description:** give the tree a right 
            - **Pre-Conditions:** right instance is created
            - **Post-Conditions:** make the tree have right side
            - **Visibility:** Public
        - **prototype:** getData();
            - **Description:** give the Tree Data
            - **Pre-Conditions:** Data is created
            - **Post-Conditions:** Give the tree data for the left and right
            - **Visibility:** Public
       - **prototype:** getLeft();
            - **Description:** make sure the tree can get the left
            - **Pre-Conditions:** getleft is created
            - **Post-Conditions:** Make sure the tree can get the left side values
            - **Visibility:** Public
        - **prototype:** setData();
            - **Description:** Data is set 
            - **Pre-Conditions:** getData is created
            - **Post-Conditions:** Set the Data for the Tree
            - **Visibility:** Public
      - **prototype:** setLeft();
            - **Description:** the Left is set
            - **Pre-Conditions:** setLeft is created
            - **Post-Conditions:** The left side of the tree is set
            - **Visibility:** Public
      - **prototype:** setRight
            - **Description:** the right is set
            - **Pre-Conditions:** setRight is created
            - **Post-Conditions:** The right side of the tree is set
            - **Visibility:** Public
         - Class
    - **Name:** BinaryTree
    - **Description:** Set the BinaryTree
    - **Base Class:** N/A
    - **Class Attributes:**
        - **Name:** findNode();
            - **Description:** able to find nodes
            - **Type:** bool
            - **Range:** N/A
    - **Class Operations:**
        - **prototype:** BinaryTree();
            - **Description:**   it a constructor for the class
            - **Pre-Conditions:** The tree is created
            - **Post-Conditions:** just use as a consturctor 
            - **Visibility:** Public
      - **prototype:** ~BinaryTree();
        -   **Description:** it a de-constructor for the class 
         - **Pre-Conditions:** the de-constructor is created
         - **Post-Conditions:** just use as a de-consturctor 
           - **Visibility:** Public
      - **prototype:** isEmpty()const;
        - **Description:** check the tree
        - **Pre-Conditions:** A check for the tree is created
         - **Post-Conditions:** Check the tree to see if it empty or not
            - **Visibility:** Public
    -  - **prototype:** insert();
            - **Description:** able to insert stuff
            - **Pre-Conditions:** insert is created
            - **Post-Conditions:** Allow values to be inserted into the tree
            - **Visibility:** Public
     -  - **prototype:** remove();
            - **Description:** able to remove things
            - **Pre-Conditions:** remove is created
            - **Post-Conditions:** Allow to remove any value that has been inserted in the tree
            - **Visibility:** Public
    -  - **prototype:** find();
            - **Description:** able to find different values
            - **Pre-Conditions:** find is created
            - **Post-Conditions:** It find the values in the tree
            - **Visibility:** Public
    
## III. Source Code
```c
#pragma once
#include "Renderer2D.h"

class TreeNode
{
public:
	TreeNode(int value);
	~TreeNode();

	bool hasLeft() { return (m_left != nullptr); }
	bool hasRight() { return (m_right != nullptr); }

	int getData() { return m_value; }
	TreeNode* getLeft() { return m_left; }
	TreeNode* getRight() { return m_right; }

	void setData(int value) { m_value = value; }
	void setLeft(TreeNode* node) { m_left = node; }
	void setRight(TreeNode* node) { m_right = node; }

	void draw(aie::Renderer2D*, int x, int y, aie::Font* g_systemFont, bool selected = false);
private:
	// this could also be a pointer to another object if you like
	int m_value;
	// node's children
	TreeNode* m_left;
	TreeNode* m_right;


};
```c
#include "TreeNode.h"
#include "Font.h"
#include <iostream>

extern aie::Font* g_systemFont;
TreeNode::TreeNode(int value)
{
	 m_left = nullptr;
	 m_right = nullptr;
}

TreeNode::~TreeNode()
{

}

void TreeNode::draw(aie::Renderer2D* renderer, int x, int y, aie::Font* g_systemFont, bool selected)
{
	static char buffer[10];

	sprintf(buffer, "%d", m_value);

	renderer->setRenderColour(1, 1, 0);
	renderer->drawCircle(x, y, 30);

	if (selected == true)
		renderer->setRenderColour(.5, .5, 0);
	else
		renderer->setRenderColour(0, 0, 0);
	renderer->drawCircle(x, y, 28);

	renderer->setRenderColour(1, 1, 1);	
	renderer->drawText(g_systemFont, buffer, x - 12, y - 10);
};
```c
#pragma once
#include "TreeNode.h"


class BinaryTree
{
	struct Node;
public:
	BinaryTree() {}
	~BinaryTree() {}

	bool isEmpty() const;
	void insert(int a_nValue);
	void remove(int a_nValue);
	TreeNode* find(int a_nValue);
	void draw(aie::Renderer2D* renderer,aie::Font* g_systemFont, TreeNode* selected = nullptr);
private:
	bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent);
	void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode* selected = nullptr);
	TreeNode* m_pRoot;
};
```c
#include "BinaryTree.h"

void BinaryTree::draw(aie::Renderer2D* renderer,aie::Font* g_systemFont, TreeNode* selected)
{
	draw(renderer, m_pRoot, 640, 680, 640, g_systemFont ,selected);
	
}

void BinaryTree::draw(aie::Renderer2D* renderer, TreeNode* pNode, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode* selected)
{

	horizontalSpacing /= 2;

	if (pNode)
	{
		if (pNode->hasLeft())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x - horizontalSpacing, y - 80);
			draw(renderer, pNode->getLeft(), x - horizontalSpacing, y - 80, horizontalSpacing, g_systemFont, selected);
		}

		if (pNode->hasRight())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x + horizontalSpacing, y - 80);
			draw(renderer, pNode->getRight(), x + horizontalSpacing, y - 80, horizontalSpacing, g_systemFont, selected);
		}
		
		pNode->draw(renderer, x, y, g_systemFont, (selected == pNode));
	}
}

bool BinaryTree::isEmpty() const
{
	if (m_pRoot != nullptr)
	{
		m_pRoot == nullptr;
		
		return false;
	}
	return true;
}

void BinaryTree::insert(int a_nValue)
{
	TreeNode* current;
	TreeNode* parent;

	if (isEmpty())
	{
		m_pRoot = new TreeNode(a_nValue);
		m_pRoot == nullptr;
		return;
	}	
	else
	{
		current = m_pRoot;
		return;
	}
	
	while (current != nullptr)
	{
		if (current->getData() < a_nValue)
		{
			current->getLeft();
			current = current->getLeft();
		}
		else if (current->getData() > a_nValue)
		{
			current->getRight();
			current = current->getRight();
		}
		else if (current->getData() == a_nValue)
			return;
	}

	if (a_nValue < current->getData())
	{
		parent->getLeft();
		current = parent->getLeft();
	}
	else if (a_nValue > parent->getData())
	{
		parent->getRight();
		current = parent->getRight();
	}
}  

bool BinaryTree::findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent)
{
	TreeNode* current = m_pRoot;

	current = m_pRoot;
	while (current != nullptr)
	{
		if (a_nSearchValue == current->getData())
		{
			return true;
		}
		else if(a_nSearchValue < current->getData())
		{
			current->getLeft();
			current = m_pRoot->getLeft();
		}
		else
		{
			current->getRight();
			current = m_pRoot->getRight();
		}
	}
	return false;
}

void BinaryTree::remove(int value)
{
	TreeNode* currentNode;
	TreeNode* ParentNode;

	while (ParentNode != nullptr)
	{
		if (currentNode->hasRight())
		{
			currentNode = ParentNode;
			currentNode = currentNode->getRight();
		}

		while (currentNode->hasLeft())
		{
			currentNode = ParentNode;
			currentNode = currentNode->getLeft();
		}
		
		if(ParentNode->getLeft())
		{
			currentNode->getLeft();
			currentNode = currentNode->getRight();
			delete currentNode;
		}

		if (ParentNode->getRight())
		{
			currentNode->getRight();
			currentNode = currentNode->getRight();
			delete currentNode;
		}
		
		if (currentNode != nullptr)
		{
			if (ParentNode->getLeft())
			{
				ParentNode->setLeft(currentNode);
			}
			else if (ParentNode->getRight())
			{
				currentNode->setRight(ParentNode);
			}
			else
			{
				delete m_pRoot;
			}
		}
	}
}

TreeNode * BinaryTree::find(int a_nValue)
{
	return nullptr;
};
```c
#pragma once
#include "Application.h"
#include "BinaryTree.h"
#include "TreeNode.h"

class CDDS_BinaryTreesApp: public aie::Application
{
public:
	BinaryTree  m_binaryTree;
	TreeNode* m_selectedNode;
	virtual bool startup();
	virtual void shutdown();

	virtual void update(float deltaTime);
	virtual void draw();
protected:
	aie::Renderer2D*	m_2dRenderer;
	aie::Font*			m_font;
};
```c
#include "CDDS_BinaryTreesApp.h"
#include "BinaryTree.h"
#include "Application2D.h"
#include "Font.h"
#include "Input.h "
#include "imgui.h"

aie::Font* g_systemFont = nullptr;

bool CDDS_BinaryTreesApp::startup()
{
	m_2dRenderer = new aie::Renderer2D();
	g_systemFont = new aie::Font("./font/consolas.ttf", 32);
	return true;
}

void CDDS_BinaryTreesApp::shutdown()
{

}

void CDDS_BinaryTreesApp::update(float deltaTime)
{
	aie::Input* input = aie::Input::getInstance();

	static int value = 0;
	ImGui::InputInt("Value", &value);

	if (ImGui::Button("Insert", ImVec2(50, 0)))
	{
		m_binaryTree.insert(value);
		m_selectedNode = m_binaryTree.find(value);
	}

	if (ImGui::Button("Remove", ImVec2(50, 0)))
	{
		m_binaryTree.remove(value);
	}

	if (ImGui::Button("Find", ImVec2(50, 0)))
	{
		m_selectedNode = m_binaryTree.find(value);
	}

	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
		quit();
}

void CDDS_BinaryTreesApp::draw()
{
	// wipe the screen to the background colour
	clearScreen();
	// begin drawing sprites
	m_2dRenderer->begin();
	// draw your stuff here!
	m_binaryTree.draw(m_2dRenderer, m_font, m_selectedNode);
	// output some text
	m_2dRenderer->drawText(g_systemFont, "Press ESC to quit", 0, 0);
	// done drawing sprites
	m_2dRenderer->end();
};
```c
#pragma once

#include "Application.h"
#include "Renderer2D.h"

class Application2D : public aie::Application {
public:

	Application2D();
	virtual ~Application2D();

	virtual bool startup();
	virtual void shutdown();

	virtual void update(float deltaTime);
	virtual void draw();

protected:

	aie::Renderer2D*	m_2dRenderer;
	aie::Texture*		m_texture;
	aie::Texture*		m_shipTexture;
	aie::Font*			m_font;

	float m_cameraX, m_cameraY;
	float m_timer;
};
```c
#include "Application2D.h"
#include "Texture.h"
#include "Font.h"
#include "Input.h"

Application2D::Application2D() {

}

Application2D::~Application2D() {

}

bool Application2D::startup() {
	
	m_2dRenderer = new aie::Renderer2D();

	m_texture = new aie::Texture("./textures/numbered_grid.tga");
	m_shipTexture = new aie::Texture("./textures/ship.png");

	m_font = new aie::Font("./font/consolas.ttf", 32);
	
	m_cameraX = 0;
	m_cameraY = 0;
	m_timer = 0;

	return true;
}

void Application2D::shutdown() {
	
	delete m_font;
	delete m_texture;
	delete m_shipTexture;
	delete m_2dRenderer;
}

void Application2D::update(float deltaTime) {

	m_timer += deltaTime;

	// input example
	aie::Input* input = aie::Input::getInstance();

	// use arrow keys to move camera
	if (input->isKeyDown(aie::INPUT_KEY_UP))
		m_cameraY += 500.0f * deltaTime;

	if (input->isKeyDown(aie::INPUT_KEY_DOWN))
		m_cameraY -= 500.0f * deltaTime;

	if (input->isKeyDown(aie::INPUT_KEY_LEFT))
		m_cameraX -= 500.0f * deltaTime;

	if (input->isKeyDown(aie::INPUT_KEY_RIGHT))
		m_cameraX += 500.0f * deltaTime;

	// exit the application
	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
		quit();
}

void Application2D::draw() {

	// wipe the screen to the background colour
	clearScreen();

	// set the camera position before we begin rendering
	m_2dRenderer->setCameraPos(m_cameraX, m_cameraY);

	// begin drawing sprites
	m_2dRenderer->begin();

	// demonstrate animation
	m_2dRenderer->setUVRect(int(m_timer) % 8 / 8.0f, 0, 1.f / 8, 1.f / 8);
	m_2dRenderer->drawSprite(m_texture, 200, 200, 100, 100);

	// demonstrate spinning sprite
	m_2dRenderer->setUVRect(0,0,1,1);
	m_2dRenderer->drawSprite(m_shipTexture, 600, 400, 0, 0, m_timer, 1);

	// draw a thin line
	m_2dRenderer->drawLine(300, 300, 600, 400, 2, 1);

	// draw a moving purple circle
	m_2dRenderer->setRenderColour(1, 0, 1, 1);
	m_2dRenderer->drawCircle(sin(m_timer) * 100 + 600, 150, 50);

	// draw a rotating red box
	m_2dRenderer->setRenderColour(1, 0, 0, 1);
	m_2dRenderer->drawBox(600, 500, 60, 20, m_timer);

	// draw a slightly rotated sprite with no texture, coloured yellow
	m_2dRenderer->setRenderColour(1, 1, 0, 1);
	m_2dRenderer->drawSprite(nullptr, 400, 400, 50, 50, 3.14159f * 0.25f, 1);
	
	// output some text, uses the last used colour
	char fps[32];
	sprintf_s(fps, 32, "FPS: %i", getFPS());
	m_2dRenderer->drawText(m_font, fps, 0, 720 - 32);
	m_2dRenderer->drawText(m_font, "Press ESC to quit!", 0, 720 - 64);

	// done drawing sprites
	m_2dRenderer->end();
};
```c
#include "Application2D.h"
#include "CDDS_BinaryTreesApp.h"

int main() {
	
	// allocation
	auto app = new CDDS_BinaryTreesApp();

	// initialise and loop
	app->run("AIE", 1280, 720, false);

	// deallocation
	delete app;

	return 0;
};