#include<iostream>
using namespace std;

class ytchannel{
	private:                                 
	string channelname;

	int subscribers;
	
	protected:
		string myname;                           
		
	public:
	
	ytchannel(string name, string MYNAME){                            
		channelname=name;
		myname=MYNAME;
		subscribers=0;
		
		
	}
	void getinfo(){                                                           
		
	cout<<"NAME: "<< channelname<<endl;
	cout<<"MY NAME: "<< myname<<endl;
	cout<<"subscribers count: "<< subscribers<<endl;
	}
	void SUBSCIBE(){                                                      
		subscribers++;
	}
	void UNSUBSCIBE(){
		if(subscribers>0){
		
		subscribers--;}
	}
		void getname(string cname){
		
			channelname=cname;
		}
	};
class another:public ytchannel{                                              
	public:
	another(string Name,string myname):ytchannel(Name,myname){         
			
	}
	
	void test(){
		cout<<"Thank you "<< myname<<endl;                             
	}
};
	
	


int main(){
	ytchannel youtube("clash royale","LOVESH SHARMA");
	ytchannel youtube2("clash of clans","LOVESH SHARMA");
	
	another ytube("lovesh channel","lovesh");
	ytube.getinfo();
	ytube.test();                                                        


//	youtube.channelname="clash royale";                                     
//	youtube.myname="LOVESH SHARMA";

	youtube.SUBSCIBE();
	youtube.SUBSCIBE();
	youtube2.UNSUBSCIBE();
	youtube.getname("LOVELY");
    
    
     youtube.getinfo();
     youtube2.getinfo();
    
/*	cout<<"NAME: "<< youtube.channelname<<endl;                              
	cout<<"MY NAME: "<< youtube.myname<<endl;
	cout<<"subscribers count: "<< youtube.subscribers<<endl;
	
	cout<<"NAME: "<< youtube2.channelname<<endl;
	cout<<"MY NAME: "<< youtube2.myname<<endl;
	cout<<"subscribers count: "<< youtube2.subscribers<<endl;*/
	
	system("pause>0");
	
	
}