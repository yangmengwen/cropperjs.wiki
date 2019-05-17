### 最近公司项目要求做一个上传照片并裁剪为一寸照片的功能，中间遇到各种坑，最后还好都解决了，下面是我的踩坑之路
> 先下载cropperjs，也可以直接npm cropperjs
> 在组件里引入cropperjs，我是把他写成一个组件引用，需要的同学可以自行设计
> 在需要的页面引入该组件
```
<template>
	<div id="demo">
		<!-- 遮罩层 -->
		<div class="container" v-show="panel">
			<div>
				<img id="image" :src="url" alt="Picture">
			</div>
			<button type="button" id="button" @click="commit" style="background:#1AAD19">确定</button>
			<button type="button" id="cancel" @click="cancel">取消</button>
		</div>
		<div class="vue-box">
			<div class="show">
				<div class="picture" :style="'backgroundImage:url('+headerImage+')'"></div>
			</div>
			<input type="file" class="file" accept="image/*" capture="camera" multiple @change="change" v-if="appOs == 'android'">
			<input type="file" class="file" accept="image/png,image/jpg,image/jpeg" @change="change" v-else>
		</div>

	</div>
</template>
```
