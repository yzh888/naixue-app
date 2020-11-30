<template>
	<view>
		
	</view>
</template>

<script>
	export default {
		data() {
			return {
				remark:'',
				quickInputs:['请放门把手上','请放门口','请放前台桌上','如地址封闭管理，请电话与我联系']
			};
		},
		onLoad({remark}) {
			this.remark = remark;
		},
		computed:{
			remarkLength(){
				return this.remark.length;
			},
			isDanger(){
				return this.remark.length>50;
			}
		},
		methods:{
			handleQuickInput(item){
				this.remark = this.remark.concat(' ',item);
			},
			submit(){
				uni.navigateTo({
					url:'/pages/pay/pay?remark=' + this.remark
				});
			}
		}
	};
</script>

<style lang="scss" scoped>
.container {
	padding: 30rpx 40rpx;

	.textarea {
		position: relative;

		.remark {
			border-radius: 8rpx;
			padding: 30rpx 40rpx;
			height: 320rpx;
			color: $font-size-base;
		}

		.tips {
			position: absolute;
			bottom: 30rpx;
			right: 40rpx;
		}
	}

	.quick-inputs {
		padding-right: 20rpx;

		.quick-input {
			background-color: #ffffff;
			border: 2rpx solid $color-primary;
			color: $color-primary;
			font-size: $font-size-base;
			padding: 16rpx 26rpx;
			margin-right: 20rpx;
			margin-bottom: 20rpx;
		}
	}

	.submit-btn {
		width: 90%;
		height: 80rpx;
		border-radius: 40rpx;
		line-height: 80rpx;
	}
}
</style>
