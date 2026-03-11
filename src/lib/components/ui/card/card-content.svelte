<script lang="ts">
  import { cn } from '$lib/utils';
  let { class: className = '', children, ...props }: { class?: string; children?: any; [key: string]: any } = $props();
</script>
<div class={cn('p-6 pt-0', className)} {...props}>
  {@render children?.()}
</div>
