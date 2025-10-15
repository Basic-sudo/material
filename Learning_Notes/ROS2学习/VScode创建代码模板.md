cpp通过创建cpp.json文件创建，python通过python.json创建
	"Print to console": {

		"prefix": "代码片段提示词",     在代码中打出这个提示词补齐即可自动补全body中的代码  
		"body": [    代码片段主题
		],
		"description": ""    注释，方便查阅这段嗲吗的作用
	}
    1、需要注意的是代码主题中每一行都需要用"",包括起来。
    2、已经有双引号的语句需要哟ing转义字符包括起来，例如"node_name"则需要改为\"node_name\"
    3、用Tab键补齐的地方需要换成空格补齐。