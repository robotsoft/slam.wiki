# Project comments

```
/**
* xxxx developed by xxxx team
*
* Copyright 201x by xxxx, xxxx, Co., LTD.,
* [address].
* All rights reserved.
*
* This software is the confidential and proprietary information
* of [company name]. ("Confidential Information"). You
* shall not disclose such Confidential Information and shall use
* it only in accordance with the terms of the license agreement
* you entered into with [company name].
*/
```

# File comments
```
/**
* $Id:$
*
* @file template_main_for_doxygen.c
* @brief This file contains the routine which counts the number of occurrence of
each C keyword.
*
* @author xxxx (xxxx@xxx.xxx)
* @version 1.2
*
* $Log:$
*/
```

# Function comments

```
/**
* @brief This function finds a word in a table. (No side effects)
* @fn int BinarySearch(char* szWord, Keyword table[], int iMax)
* @param szWord [in] The word to search
* @param table[] [in] Keyword table
* @param iMax [in] The maximum index of keyword table
* @return The index of a table. .1 if failed to find a word
*
* @author xxxx
* @note This function finds a word in a table. (No side effects)
*/
int
BinarySearch(char* szWord, Keyword table[], int iMax)
{
................
}
```