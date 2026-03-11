<script lang="ts">
  import { cn } from '$lib/utils';
  let { class: className = '', children, ...props }: { class?: string; children?: any; [key: string]: any } = $props();
</script>
<h3 class={cn('font-semibold leading-none tracking-tight', className)} {...props}>
  {@render children?.()}
</h3>
