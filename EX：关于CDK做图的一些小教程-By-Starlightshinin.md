**_由阿藤于22年三月份留下的QQ聊天记录恢复，配图画质很烂，往后可能会更新_**  
https://sharechain.qq.com/c0368ba68a204f4fbbdcd4ac87812f2a←高清图文在这儿 回头有空把他搬过来

——像这样的  

![001](https://user-images.githubusercontent.com/113434873/208292594-b2cdc4e3-ac27-42db-97c6-c7e62eaaa107.jpg)  

——先筛选模型，找一个机场地面  

![002](https://user-images.githubusercontent.com/113434873/208292608-e0cc8879-1f3e-49ee-b4f3-e32f44621bec.jpg)
![003](https://user-images.githubusercontent.com/113434873/208292616-92c31e1f-1043-4f9c-8b79-2f59742d8af1.jpg)  

——导出这两个贴图  

![004](https://user-images.githubusercontent.com/113434873/208292653-c695827c-8591-4627-95cc-b74786dc9e2b.jpg)  

——将这两个文件填充成灰色，记得处理alpha通道  

![005](https://user-images.githubusercontent.com/113434873/208292669-286c0a99-05aa-4150-8bbc-b2774394178d.jpg)
![006](https://user-images.githubusercontent.com/113434873/208292672-d330e82e-174b-44d2-8022-f3b94129e094.jpg)
![007](https://user-images.githubusercontent.com/113434873/208292677-0609f114-6a39-4081-ac70-11add101dd47.jpg)  

——随后都储存为.tga格式  

![008](https://user-images.githubusercontent.com/113434873/208292737-8f156f43-9acd-42a6-8769-75a9306ad610.jpg)  

——将其复制到...\WarThunderCDK\develop\assets\gameres\aircrafts目录下任意新建一个文件夹内，这里我建了个ground文件夹  

![009](https://user-images.githubusercontent.com/113434873/208292773-1785211a-cd54-47d1-beae-aaf590f9d1d1.jpg)
![010](https://user-images.githubusercontent.com/113434873/208292810-69b68968-ed1b-4c8a-87bf-fb2ec9f418c6.jpg)
![011](https://user-images.githubusercontent.com/113434873/208292904-bd0d0b11-b450-4ed8-9520-0157aba1e1da.jpg)  

——随后重启cdk能看到地面贴图变灰了  

![012](https://user-images.githubusercontent.com/113434873/208292920-766f48eb-8ed3-4d2e-86ee-89255d92cfab.jpg)  

——记住这里的文件名随后要用  

![013](https://user-images.githubusercontent.com/113434873/208292925-0b6ecdb2-6af2-4ad2-8762-de2590723785.jpg)  

——然后点开你要预览的载具模型(自定义涂装也是同样的方法直接复制到...\WarThunderCDK\develop\assets\gameres\aircrafts目录下任意新建一个文件夹内能直接在cdk中预览，tga格式，alpha通道全黑，和replace_tex写法一样的那种)  

![014](https://user-images.githubusercontent.com/113434873/208292931-3ce3ae4d-4263-44e8-8adb-6c459dfdcc2d.jpg)  

——按图中选项更改设置  

![015](https://user-images.githubusercontent.com/113434873/208292973-9f1199d0-a0d0-4cbf-a208-863a5a90fa3b.jpg)
![016](https://user-images.githubusercontent.com/113434873/208292976-1472445c-18c7-4204-8840-373c68396efc.jpg)
![017](https://user-images.githubusercontent.com/113434873/208292979-ff6abd81-8db3-45fa-86bd-0bfde7513ea7.jpg)  

——点击这个添加额外的模型预览  

![018](https://user-images.githubusercontent.com/113434873/208292986-0b416ad6-fe3d-40fa-b134-b97f6e01379d.jpg)  

——筛选模型  

![019](https://user-images.githubusercontent.com/113434873/208292994-9a8cd927-4adf-4c98-82eb-50e48a649f29.jpg)  

——找到地面模型确认  

![020](https://user-images.githubusercontent.com/113434873/208293004-5174917f-1126-4835-9fe9-2dd2f7f2e475.jpg)  

——地面添加进来了从这里更改y轴高度将其与预览模型底面接触  

![021](https://user-images.githubusercontent.com/113434873/208293009-2cbf73ae-074a-48ca-91c2-6f12331c37d6.jpg)  

——在环境设置里面更改时间  

![022](https://user-images.githubusercontent.com/113434873/208293017-c423ed2b-8c1b-4845-a71a-121e56ce9b31.jpg)
![023](https://user-images.githubusercontent.com/113434873/208293019-a6a76279-d7ab-479e-b70e-2d415a3a7e12.jpg)  

——这里可以旋转模型  

![024](https://user-images.githubusercontent.com/113434873/208293034-eac11f88-e312-422f-b839-16da22fc2070.jpg)  

这个按键可以更改视角范围，可以自己随意调整尝试一下，我这里用的30  

![025](https://user-images.githubusercontent.com/113434873/208293045-aa02f193-7b08-4853-8d0e-96517a3c5d7f.jpg)  

——保证远距离不会变低模点一下这个  

![026](https://user-images.githubusercontent.com/113434873/208293125-8da97fdf-fc68-4af2-add5-661bcec281db.jpg)  

设置一下截图选项  

![027](https://user-images.githubusercontent.com/113434873/208293149-e0313c5d-5c06-4b42-ace6-ec4c191c9ea0.jpg)  

——横向分辨率  
纵向分辨率  
框选仅保存模型截图，这样输出的截图会是有一个带alpha通道的tga文件  

![028](https://user-images.githubusercontent.com/113434873/208293169-c986869a-7cbd-4997-b91e-8bf9b68c8251.jpg)  

——按下截图键  
![029](https://user-images.githubusercontent.com/113434873/208293197-f114eb7a-dc79-41ff-a704-11ae18f04452.jpg)  

你会在cdk根目录直接得到一个透明背景带地面的截图  
![030](https://user-images.githubusercontent.com/113434873/208293216-8f8b78f7-cb49-4008-b725-8838180255a8.jpg)  

——然后就是ps的事情了  
![031](https://user-images.githubusercontent.com/113434873/208293217-9b745a99-5d2c-42e5-9753-959713f0500b.jpg)  

当然可以取消这个隐藏额外的地面贴图来截一张只有载具的图方便后期处理  
![032](https://user-images.githubusercontent.com/113434873/208293241-337dff6e-5bab-44da-b17b-6bd7b76a5971.jpg)  

——最终效果，附个logo  
![033](https://user-images.githubusercontent.com/113434873/208293254-d7141a89-b777-42d0-a11d-7779fd63f811.jpg)
![034](https://user-images.githubusercontent.com/113434873/208293257-78000338-6a09-455c-8c24-b8c446c0e8ff.jpg)
![036](https://user-images.githubusercontent.com/113434873/208293267-298a630f-bd37-441e-965e-0e8c6784e306.gif)  

——Q: 地面贴图 是不是要备份一下？还是说随便？  

——A: 不需要，他不会替换原来的文件  

——这个添加的都是额外的，cdk自己会在那个文件夹里找同名贴图覆盖显示  

——甚至能做到这样的  

![038](https://user-images.githubusercontent.com/113434873/208293364-88b688ce-9ccc-4081-86e9-10086148531e.jpg)  

——飞机的话记得右边隐藏一下jetflame  

——L0: 一次可以放多个么？整多个进去直接开始搭场景  

——Ss: 哦你说模型，那不行，只能放一个，不然我也想直接搭场景了，这个限制还是有的。  

——L0: 这个限制还是有的咯  

——Ss: 你可以尝试把炮塔的全部隐藏掉，车体截一张，然后车体隐藏 旋转截一张  

——Og：然后ps合体是吧  

——Ss：不过阴影之类的要额外自己绘制了  

——Ss：主要是模型有些不存在履带，不然无脑keyshot就完事了  

![041](https://user-images.githubusercontent.com/113434873/208293440-9428c5d4-438f-4058-8034-11fb94ab03cb.jpg)  

——Ss：评价是：打嗝不如keyshot
