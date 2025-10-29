<template>
	<web-view :src="conf.kefu_url"></web-view>
</template>

<script>
	export default {
		data() {
			return {
				conf: {},
			}
		},
		onLoad() {
			this.init();
		},
		methods: {
			init(){
				this.app.ajax({
					url: "/config/get",
					success:(res)=> {
						this.conf = res.data
					},
				});
			},
		}
	}
</script>

<style>
</style>