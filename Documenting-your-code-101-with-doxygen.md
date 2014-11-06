[Our presentation](https://dl.dropboxusercontent.com/u/51467464/Narz%C4%99dzie%20Doxygen.pdf)
# How to use doxygen?
    /** Demonstration class for documentation Doxygen
	*
	* Class demonstration designed to show the operation of the documentation in the code.
	*
	* @date 30.10.2014
	* @authors Paulina Jankowska, Tomasz Chrosniak
	*/

    class DoxygenTestClass
	{

	private:
		/** Private attribute.
		*
		* Private elements are not displayed in the generated documentation.
		*/
		int member1;

		/** Private method.
		*
		* Private elements are not included.
		*
		* @param param1 parameter
		* @see member2
		*/
		void privateMethod1(int param1);

	protected:
		char member2; /**< Attribute protected with documentation on the same line (inline). In this type of documentation everything is located before the first dot is treated as a shortened description. All the rest is treated as a detailed description. You can use the links on here, for example: {link publicMember1}.  */

	public:
		/** Attribute public with full documentation style.
		*
		* As in the case of records inline, all the first dot is treated as a detailed description.
		* For detailed description can eg. Paste code snippets, as below:
		*
		*     metoda2(param1,param2);
		*
		* This fragment must be preceded by four spaces. It will be marked on the side a suitable way.
		*/
		int publicMember1;

		/** Here you will find an example of public methods.
		*
		* There are the commands such as param, return. They allow you to add a description to describe the parameters and the value returned by a method.
		* This command is also available throw (or throws), which allows you to specify the type of exception that can occur.
		*
		* @param parametr1 Parameters can be described in the param command. Unlabeled parameters not displayed in the list of parameters. In addition, doxygen will warn us that one of the parameters does not have its own documentation.
		* @throws NullPointerException Description of exception consists of a name and a description of the exception.
		* @throws IOException
		* @return Here you can put a description of the return value.
		* @see Here you can put links to other defined elements.
		*/
		virtual int metoda1(int parametr1, double parametr2);

		/** Here is a description of another method.
		*
		* @see publicMember1
		*/
		int metoda2(int parametr1/**< [in] Description of input parameter can also be placed in line for the parameter. Additionally, you can use the optional determine the direction of data flow for a given parameter. */, double parametr2/**< [out] Description of the output parameter placed in the line. */)
		{
			publicMember1 = parametr1;
			return metoda1(parametr1, parametr2);
		}

		//DoxygenTestClass();
		//DoxygenTestClass();

	};