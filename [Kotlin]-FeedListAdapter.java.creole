package com.an.paginglibrary.sample.adapters

import android.content.Context
import android.support.v7.widget.RecyclerView
import android.text.Spannable
import android.text.SpannableString
import android.text.style.ForegroundColorSpan
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.paging.PagedListAdapter
import com.an.paginglibrary.sample.R
import com.an.paginglibrary.sample.databinding.FeedItemBinding
import com.an.paginglibrary.sample.databinding.NetworkItemBinding
import com.an.paginglibrary.sample.model.Article
import com.an.paginglibrary.sample.utils.AppUtils
import com.an.paginglibrary.sample.utils.NetworkState
import com.squareup.picasso.Picasso

class FeedListAdapter(private val context: Context) :
    PagedListAdapter<Article, RecyclerView.ViewHolder>(Article.DIFF_CALLBACK) {
    private var networkState: NetworkState? = null

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        val layoutInflater = LayoutInflater.from(parent.context)
        return if (viewType == TYPE_PROGRESS) {
            val headerBinding = NetworkItemBinding.inflate(layoutInflater, parent, false)
            NetworkStateItemViewHolder(headerBinding)
        } else {
            val itemBinding = FeedItemBinding.inflate(layoutInflater, parent, false)
            ArticleItemViewHolder(itemBinding)
        }
    }

    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        when (holder) {
            is ArticleItemViewHolder -> holder.bindTo(getItem(position))
            is NetworkStateItemViewHolder -> holder.bindView(networkState)
        }
    }

    private fun hasExtraRow(): Boolean = networkState != null && networkState != NetworkState.LOADED

    override fun getItemViewType(position: Int): Int =
        if (hasExtraRow() && position == itemCount - 1) {
            TYPE_PROGRESS
        } else {
            TYPE_ITEM
        }

    fun setNetworkState(newNetworkState: NetworkState) {
        val previousState = this.networkState
        val previousExtraRow = hasExtraRow()
        this.networkState = newNetworkState
        val newExtraRow = hasExtraRow()
        if (previousExtraRow != newExtraRow) {
            if (previousExtraRow) {
                notifyItemRemoved(itemCount)
            } else {
                notifyItemInserted(itemCount)
            }
        } else if (newExtraRow && previousState != newNetworkState) {
            notifyItemChanged(itemCount - 1)
        }
    }

    inner class ArticleItemViewHolder(private val binding: FeedItemBinding) :
        RecyclerView.ViewHolder(binding.root) {

        fun bindTo(article: Article?) {
            binding.itemImage.visibility = View.VISIBLE
            binding.itemDesc.visibility = View.VISIBLE

            val author = if (article?.author.isNullOrEmpty()) {
                context.getString(R.string.author_name)
            } else {
                article?.author
            }

            val titleString = context.getString(R.string.item_title, author, article?.title)
            val spannableString = SpannableString(titleString)
            spannableString.setSpan(
                ForegroundColorSpan(context.getColor(R.color.secondary_text)),
                titleString.lastIndexOf(author!!) + author.length + 1,
                titleString.lastIndexOf(article.title) - 1, Spannable.SPAN_EXCLUSIVE_EXCLUSIVE
            )

            binding.itemTitle.text = spannableString
            binding.itemTime.text = context.getString(
                R.string.item_date,
                AppUtils.getDate(article?.publishedAt),
                AppUtils.getTime(article?.publishedAt)
            )
            binding.itemDesc.text = article?.description
            Picasso.get().load(article?.urlToImage).resize(250, 200).into(binding.itemImage)
        }
    }

    inner class NetworkStateItemViewHolder(private val binding: NetworkItemBinding) :
        RecyclerView.ViewHolder(binding.root) {

        fun bindView(networkState: NetworkState?) {
            if (networkState != null && networkState.status == NetworkState.Status.RUNNING) {
                binding.progressBar.visibility = View.VISIBLE
            } else {
                binding.progressBar.visibility = View.GONE
            }

            if (networkState != null && networkState.status == NetworkState.Status.FAILED) {
                binding.errorMsg.visibility = View.VISIBLE
                binding.errorMsg.text = networkState.msg
            } else {
                binding.errorMsg.visibility = View.GONE
            }
        }
    }

    companion object {
        private const val TYPE_PROGRESS = 0
        private const val TYPE_ITEM = 1
    }
}
